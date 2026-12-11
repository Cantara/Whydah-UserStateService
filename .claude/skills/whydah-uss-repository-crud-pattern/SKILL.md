---
name: whydah-uss-repository-crud-pattern
description: Explains USS's hand-rolled JPA `Repository`/`CRUDRepository` base classes (own `EntityManagerFactory`, manual `EntityTransaction` per call, no Spring Data) and the exact boilerplate to add a new entity+repository pair, including the hardcoded managed-class list and the non-functional `cascadeDeleteById`/`DeletionHelper` path. Use this when adding a 5th entity/repository to Whydah-UserStateService, when a new repository method needs to open/close an `EntityManager`, or when deciding whether `cascadeDeleteById` is safe to call.
---

# USS repository/CRUD pattern

USS does not use Spring Data (or any DI container) for persistence. It rolls its own
two-level abstract hierarchy in `src/main/java/net/whydah/uss/util/repository/`:

- **`Repository<T, K>`** — owns the single `EntityManagerFactory` (`emf`, built with
  `HibernatePersistenceProvider().createContainerEntityManagerFactory(...)`, not
  `persistence.xml`) and declares the CRUD contract as package-private `abstract` methods.
- **`CRUDRepository<T, K> extends Repository<T, K>`** — implements every one of those
  methods against plain `EntityManager`/`EntityTransaction` calls.
- **Concrete repositories** (`net.whydah.uss.repository.*`, e.g. `AppStateRepository`,
  `LoginUserStatusRepository`, `OldUserRepository`, `DeletedUserRepository`) — each just
  `extends CRUDRepository<XxxEntity, String>`, implements `getClassType()`, and adds its own
  JPQL finder methods.

There are only 4 entity/repository pairs today, all keyed by `String`.

## The exact boilerplate for a 5th entity+repository pair

1. **Entity** (`net.whydah.uss.entity`), matching the existing shape exactly:
   ```java
   @Entity
   @Data                         // lombok
   @Table(name="YOUR_TABLE")
   public class YourEntity implements Serializable {
       @Id
       protected String id;
       // other fields...
   }
   ```
   No entity in this codebase uses `@GeneratedValue` or an active `@UuidGenerator` —
   `AppStateEntity` even has `//@UuidGenerator` commented out as dead leftover. **IDs are
   always assigned by the caller before `insert()`**, e.g.
   `ImportUserModuleImpl.java:59` (`user.setId(x.getUid())`) and
   `DetectOldUserModuleImpl.java:43` (`old_user.setId(x.getId())`) copy an id in from an
   upstream object. If you call `insert()` on an entity with a null `@Id`, it fails at
   commit (PK constraint), not at `persist()`.

2. **Register the entity class in `Repository.java`'s hardcoded managed-class list**
   (`archiverPersistenceUnitInfo().getManagedClassNames()`, lines ~190-196):
   ```java
   return Arrays.asList("net.whydah.uss.entity.AppStateEntity",
           "net.whydah.uss.entity.LoginUserStatusEntity",
           "net.whydah.uss.entity.OldUserEntity",
           "net.whydah.uss.entity.DeletedUserEntity"
           );
   ```
   There is no `persistence.xml` — this literal list (plus `excludeUnlistedClasses()
   returning false`, which only enables a secondary classpath scan) is the only place Hibernate
   learns about your entity. Forgetting to add it here is easy to miss because nothing fails
   to compile; you just get `IllegalArgumentException: Unknown entity` the first time a query
   touches the new type.

3. **Repository** (`net.whydah.uss.repository`):
   ```java
   public class YourRepository extends CRUDRepository<YourEntity, String> {
       @Override
       public Class<YourEntity> getClassType() {
           return YourEntity.class;
       }
       // custom finders go here, see below
   }
   ```

4. **Wire it in by hand** — there is no DI container for repositories. `APIService`
   (`src/main/java/net/whydah/uss/service/APIService.java:25-28`) just does
   `XxxRepository xxxRepository = new XxxRepository();` as a field plus a
   `getRepositoryXxx()` getter. Follow that exact pattern for the new repository; nothing
   scans for or auto-registers repository subclasses.

5. **Schema**: this skill doesn't cover migrations — see the separate
   `whydah-uss-flyway-dual-db-migration` skill for the h2/postgres dual-folder DDL rules
   you'll also need.

6. **Tests**: see `whydah-uss-testing-pattern` for what `@BeforeEach`/`@AfterAll` cleanup a
   new repository needs in `APIServiceTest`.

## Writing a custom finder method

Existing finders (`LoginUserStatusRepository.findByEmail`, `OldUserRepository.findOldUsersForDeleteOperation`)
follow one shape — call the protected `findWithQuery`/`countWithQuery` helpers from
`CRUDRepository` with JPQL + a parameter map built via `FluentHashMap.map(key, value)`
(`net.whydah.uss.util.FluentHashMap`, a one-off `HashMap` with a fluent `.with()`):

```java
public List<OldUserEntity> findOldUsersForDeleteOperation(LocalDateTime olderThanThisDate) {
    return findWithQuery("SELECT a FROM OldUserEntity a WHERE a.notified IS true AND a.lastLoginTime <= :oldDate",
            FluentHashMap.map("oldDate", olderThanThisDate));
}
```

`CountQueryHelper` (`util/repository/CountQueryHelper.java`) exists for converting a
`CriteriaQuery` into a count query, but it's currently a dead import in
`LoginUserStatusRepository.java` — nothing in the codebase actually constructs or calls it.
Don't assume it's part of the live count path; `count()`/`countWithQuery()` on
`CRUDRepository` do their own thing with `CriteriaBuilder` / raw JPQL instead.

## `EntityManager` lifecycle — mutating methods close it, read methods don't

Every mutating method in `CRUDRepository` (`insert`, `insertAll`, `update`, `updateAll`,
`delete`, `deleteById`, `deleteAllById`, `deleteAll`) follows the same
try/commit/catch-rollback/**finally `em.close()`** shape around an `EntityTransaction`.

Every read-only method — `findById`, `findAll`, `findWithQuery`/`findWithNamedQuery`/
`findWithNativeQuery` (all overloads), `count`, `countWithQuery`, `countWithNativeQuery` —
creates its own `EntityManager` via `emf.createEntityManager()` and **never closes it**.
This is the established pattern in this file today (not something this skill is asking you
to fix), but it means every read call leaks one `EntityManager`/pooled connection until GC'd.
The Hikari pool is capped tight (`Repository.config()`: `hibernate.hikari.maximumPoolSize =
"15"`, `minimumIdle = "5"`), so a new finder method that's called frequently or in a loop can
exhaust the pool faster than you'd expect from reading just the JPA code. If you add a
hot-path finder, consider closing the `EntityManager` yourself even though the existing
methods around it don't.

## `cascadeDeleteById` / `DeletionHelper` — present but not actually wired up

`CRUDRepository` has:
```java
@Inject
private DeletionHelper deletionHelper;

@Override
public void cascadeDeleteById(K key) {
    EntityManager em = emf.createEntityManager();
    deletionHelper.delete(em, getClassType(), key);
}
```
`@Inject` here does nothing: there is no DI container in play for repositories (see step 4
above — they're all `new XxxRepository()`), and grepping the codebase confirms
`deletionHelper` is never assigned anywhere (no setter call, no `new DeletionHelper()`
anywhere outside `DeletionHelper.java` itself). **`cascadeDeleteById` will throw a
`NullPointerException` the instant it's called** — and confirmed by grep, nothing in
`src/main` or `src/test` calls it today.

Separately, `DeletionHelper.delete()` (`util/repository/DeletionHelper.java`) walks
`@OneToMany`/`@ManyToOne` reflection to cascade-delete child rows before the parent — but
**none of the four USS entities (`AppStateEntity`, `LoginUserStatusEntity`, `OldUserEntity`,
`DeletedUserEntity`) declare any `@OneToMany`/`@ManyToOne`/relationship annotation at all**.
Even if the `@Inject` were fixed, `DeletionHelper` would find zero child associations for
every entity currently in this service — its cascade logic is dead weight here, not a
feature anything in USS exercises. If you need cascade-delete semantics for a new entity
with a real parent/child relationship, don't reach for `cascadeDeleteById`/`DeletionHelper`
assuming it works; either fix the injection (replace `@Inject` with a direct
`new DeletionHelper()` field) and add the `@OneToMany`/`@ManyToOne` annotations, or just
write the plain `deleteById` + a manual child-cleanup query, matching how every other
delete path in this codebase (`delete`, `deleteById`, `deleteAllById`, `deleteAll`) already
works without it.
