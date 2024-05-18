## Introduction

Permazen makes persistence simpler and more natural for Java programmers.

Permazen's goal is to make Java persistence as **simple** as possible, doing so in a **Java-centric** manner, while remaining strictly **type safe**.

Permazen does this without sacrificing flexibility or scalability. In fact, Permazen provides a more powerful persistence solution than traditional ORM solutions like Hibernate and JPA.

Ironically, it does this by relegating the database to the simplest role possible - storing data as key/value pairs - and reimplementing the other supporting features, such as indexes, queries, schema management, command line interface, etc., in a simpler Java-centric manner.

In other words, Permazen is not trying to re-invent existing algorithms. Rather, it reimplements many of the same, well-tested ideas and algorithms used in traditional databases, but in a way that is much simpler and more natural for Java programmers to access. So simplicity and maintainability of your code are primary benefits, but as it happens, this approach also enables new solutions to several problems that traditional databases _don't_ solve for you.

The paper [Permazen: Language-Driven Persistence for Java](https://cdn.rawgit.com/permazen/permazen/master/permazen-language-driven.pdf) describes the issues that are inherent to persistence programming and how Permazen addresses them.

## A Persistence Layer

Permazen is a _Java Persistence Layer_: it provides a Java-centric view of a transactional key/value database. It is also as a general purpose serialization framework with built-in schema management, and an object indexing, reference tracking, and field change notification system.

Actually, Permazen is broken into three layers, each dependent on the one below it; you can use any or all of them:
  * **Java Layer:** Let's you interact with persistent data naturally using pure Java concepts: type-safety, collections and streams, annotations, JSR 303 validation, etc.
  * **Core API Layer:** Implements the actual encoding of data, indexing, and schema definition/verification
  * **Key/Value Layer:** A very simple API exposing a transactional, sorted binary key/value datastore

Because of the simplicity of the key/value layer API, Permazen can be easily ported to any transactional, sorted key/value store. Permazen includes key/value adapters for several popular databases, such as [Google Spanner](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/spanner/SpannerKVDatabase.html), [RocksDB](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/rocksdb/RocksDBKVDatabase.html), [LevelDB](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/leveldb/LevelDBKVDatabase.html), [Oracle's Berkeley DB](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/bdb/BerkeleyKVDatabase.html), and any [SQL database](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/sql/package-summary.html).

Permazen also includes [RaftKVDatabase](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/raft/RaftKVDatabase.html), an ACID-compliant distributed key/value database based on the Raft consensus algorithm, as well as [in-memory](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/simple/SimpleKVDatabase.html), [read optimized](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/array/ArrayKVDatabase.html) and [XML flat file](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/simple/XMLKVDatabase.html) key/value stores for testing and prototyping.

### "Normal" Java vs. "Persistence" Java

Permazen tries to minimize the distinction between "normal Java" and "persistence Java".

For example, Permazen does not have or need a "query language". All data access is done through normal Java code, using objects and method calls.

Your "database schema" is defined by your Java classes and their fields. These implicitly define your one-to-one, many-to-one, and many-to-many relationships. Permazen provides tightly controlled and well-defined schema versioning support so that you can safely refactor your code freely.

Permazen also avoids design choices that would limit _scalability_. Some Permazen design choices that support scalability are:
  * Permazen runs on top of any database that can [look like](http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/KVDatabase.html) a transactional key/value store
  * Permazen avoids the use of "bottleneck" keys (e.g., auto-increment counters) that can cause high contention between transactions
  * Permazen provides support not only for indexing fields, but also tools to support building your own custom indexes, so that virtually anything you frequently query can be indexed
  * Permazen supports incremental schema migration for rolling, no-downtime software updates that involve running different versions of your code (with different schemas) on different nodes at the same time
  * Permazen does not include or require any operations that affect the entire database

Most importantly, Permazen does all of this while remaining **completely type safe**.

## Quick Example

Permazen itself is configured using just <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/package-summary.html'>a few Java annotations</a>. For example:
```java
@PermazenType
public interface Person extends PermazenObject {

    // My age
    int getAge();
    void setAge(int age);

    // My friends
    Set<Person> getFriends();
}
```

Of note:

* We are defining a database object type `Person` that has two fields:
  * An `int` field named `age` of type `int`
  * A `Set` field named `friends` with element type `Person`
* There is no setter method for the `friends` set
  * Collection fields are initially empty but always _exist_; `getFriends()` will never return `null`
* The model class can be a normal POJO, or an `abstract` class or an `interface`
  * Permazen will generate a concrete subclass that overrides/implements the declared bean property methods at runtime
* `Person` is also declared to implement the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenObject.html'><code>PermazenObject</code></a> interface
  * This makes life easier, but there is no requirement that the model class extend or implement anything
  * Permazen ensures generated subclasses always implement <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenObject.html'><code>PermazenObject</code></a>

## More Examples

Sometimes a source file is worth a thousand words, so...

```java
public interface HasName {

    @PermazenField(indexed = true)     // this field is indexed
    String getName();
    void setName(String name);

    /**
     * Find all objects of the specified type having the specified name.
     *
     * @param type type to search for
     * @param name name to search for
     * @return all objects of type {@code type} having that name
     */
    public static <T extends HasName> NavigableSet<T> findByName(Class<T> type, String name) {

        // This is how you view an indexed field
        final NavigableMap<String, NavigableSet<T>> idx = PermazenTransaction.getCurrent()
          .querySimpleIndex(type, "name", String.class).asMap();

        // Query the index for objects with the given name, if any
        final NavigableSet<T> objs = idx.get(name);

        // Return an empty set if none exist
        return objs != null ? objs : Collections.emptyNavigableSet();
    }
}

@PermazenType
public abstract class Account implements HasName {

    public abstract float getBalance();
    public abstract setBalance(float balance);

    public boolean isSuspended() {
        return this.getBalance() <= 0.0f;
    }

    /**
     * Get all users associated with this account.
     */
    @ReferencePath("<-User.account")
    public abstract NavigableSet<User> getUsers();

    /**
     * Get the total balance of all accounts.
     */
    public static double getTotalBalance() {
        return this.getTransaction().getAll().stream()
          .mapToDouble(Account::getBalance).sum().orElse(0);
    }

    /**
     * Find account(s) by name.
     */
    public NavigableSet<Account> findByName(String accountName) {
        return HasName.findByName(Account.class, accountName);
    }
}

@PermazenType
public abstract class User implements HasName {

    @NotNull
    @Pattern("[a-z][a-z0-9]+")
    @PermazenField(indexed = true, unique = true)
    public abstract String getUsername();
    public abstract void setUsername(String username);

    @NotNull
    @PermazenField(onDelete = DeleteAction.DELETE)  // if account is deleted, delete users too
    public abstract Account getAccount();
    public abstract void setAccount(Account account);

    /**
     * Find user by username (exact match).
     *
     * @param username user's username
     * @return corresponding user, or null if not found
     */
    public static User getByUsername(String username) {
        try {
            return PermazenTransaction.getCurrent().querySimpleIndex(User.class,
              "username", String.class).asMap().get(username).first();
        } catch (NoSuchElementException e) {
            return null;        // not found
        }
    }

    /**
     * Find users by username prefix and return in descending order by username.
     *
     * @param prefix username prefix
     * @return all users whose usernames start with {@code prefix}
     *  sorted in reverse order by username
     */
    public static Stream<User> getByUsernamePrefix(String prefix) {
        return PermazenTransaction.getCurrent().querySimpleIndex(User.class, "username",
          String.class).asMap().subMap(prefix, true, prefix + '\u0000', false)
          .descendingMap().values().stream().flatMap(NavigableSet::stream);
    }

    /**
     * Find some user matching the specified predicate (brute force search).
     *
     * @param predicate matching predicate
     * @return some user matching {@code predicate}, or null if none match
     */
    public static User findUser(Predicate<? super User> predicate) {
        return PermazenTransaction.getCurrent().getAll(User.class)
          .stream().filter(predicate).findAny().orElse(null);
    }

    /**
     * Create new user.
     *
     * @param username new user's username
     * @param name new user's name
     * @return the new user
     */
    @Transactional
    public static User createUser(Account account, String username, String name) {
        final User user = PermazenTransaction.getCurrent().create(User.class);
        user.setAccount(account);
        user.setUsername(username);
        user.setName(name);
        return user;
    }
}
```

### Field Types

Permazen supports three kinds of fields: **simple** atomic fields, **complex** collection fields, and lock-free **counter** fields.

#### Simple Fields

A simple field is any field that can be considered as a single atomic value and encoded into binary form. This inclues primitive types and primitive wrapper types, `String`, other usual suspects such as `Date`, `UUID`, etc., and any `Enum` type.

All simple fields have a well-defined sort order, which is also reflected in their binary encodings in the key/value store (as unsigned `byte[]` arrays).

Simple fields with **array type** up to 255 dimensions are also supported. Array types are read and written atomically by value. Array elements can have any simple type.

Simple fields also include **reference** fields, which are fields that refer to other database model objects.

You can define your own simple types by implementing the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/encoding/Encoding.html'><code>Encoding</code></a> interface.

#### Complex Fields

The supported complex field types are `Set` (actually `NavigableSet`), `List`, and `Map` (actually `NavigableMap`). Permazen includes explicit support for these types, including indexing, change notification, etc.

The complex field types support any simple field type for their **sub-field(s)**, i.e., the `Set` and `List` element, and `Map` key and value.

In the case of complex fields with primitive sub-field type, both true primitive and primitive wrapper types are supported. In the former case, null values are not allowed:

```java
@PermazenType
public abstract class Person implements PermazenObject {

    public abstract Set<Integer> wrapperSet();      // element type is java.lang.Integer

    @PermazenSetField(element = @PermazenField(type = "int"))
    public abstract Set<Integer> primitiveSet();    // element type is int

    public void test() {
        this.wrapperSet().add(null);        // OK
        this.primitiveSet().add(null);      // IllegalArgumentException!
    }
}
```

#### Counter Fields

<a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/core/CounterField.html'><code>Counter</code></a> fields are a special type optimized for lock-free addition/subtraction, allowing a high degree of concurrency. Counter fields contain a 64-bit counter value.

## Accessing Database Objects

Once you have defined your classes, programming with Permazen is all normal Java programming. There is no "query language".

A <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenTransaction.html'><code>PermazenTransaction</code></a> represents a Permazen transaction. In typical usage, a `PermazenTransaction` is associated with the current thread and made available via the static method `PermazenTransaction.getCurrent()`. For example, when using <a href='http://projects.spring.io/spring-framework/'>Spring Framework</a> and Permazen's <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/spring/PermazenTransactionManager.html'><code>PermazenTransactionManager</code></a> implementation.

You can also manage transactions yourself, creating them via `Permazen.createTransaction()`, associating them with the current thread via `PermazenTransaction.setCurrent()`, and always closing them via `PermazenTransaction.commit()` or `PermazenTransaction.rollback()`.

All state associated with Permazen objects lives in the `PermazenTransaction`; the model objects themselves are essentially stateless. When you access a field of a model object, you are implicitly pulling that field's value from the `PermazenTransaction` associated with the object. Each transaction has its own pool of representative Java objects.

If you try to access a `Person` object in a transaction after that `Person` has been deleted, you get a `DeletedObjectException`. You can check for this condition via `PermazenObject.exists()`.

### Finding Objects

There are three ways to access objects when starting from nothing: you can get the set of all objects of some type, you can get a specific object, or you can query an index.

To get all `Person`s:

```java
    // Get all people
    public static Set<Person> getAll() {
        return PermazenTransaction.getCurrent().getAll(Person.class);
    }
```

The parameter to `PermazenTransaction.getAll()` can be any Java type, including interface types, e.g.:

```java
    // Get all objects that implement the HasName interface
    public static Set<HasName> getAllNamed() {
        return PermazenTransaction.getCurrent().getAll(HasName.class);
    }
```

All objects have an internal 64-bit object ID which is represented by the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/core/ObjId.html'><code>ObjId</code></a> class. Typically you would not access objects by object ID but you can if, for example, you want to get the representative object from a new or different transaction:

```java
    public static Person find(ObjId id) {
        return PermazenTransaction.getCurrent().get(id, Person.class);
    }
```

The `get()` method simply returns a `Person` object with the specified object ID without checking whether the `Person` actually exists in the transaction; use `exists()` for that.

To query by index, use `PermazenTransaction.querySimpleIndex()`, specifying the type of value you're looking for (this may be narrower that what is actually indexed), and the name and type of the indexed field:

```java
    @PermazenField(indexed = true)
    public abstract String getLastName();
    public abstract void setLastName(String lastName);

    public static NavigableSet<Person> findByLastName(String lastName) {
        final NavigableSet<Person> peopleWithName
          = PermazenTransaction.querySimpleIndex(Person.class, "lastName", String.class).asMap().get(lastName);
        return peopleWithName != null ? peopleWithName : Collections.emptyNavigableSet();
    }
```

For primitive field types, use the wrapper type:

```java
    @PermazenField(indexed = true)
    public abstract int getAge();
    public abstract void setAge(int age);

    public static Stream<Person> findOlderThan(int age) {
        return PermazenTransaction.querySimpleIndex(Person.class, "age", Integer.class).asMap()
          .tailMap(age, false).values().stream().flatMap(NavigableSet::stream);
    }
```

For composite indexes, `PermazenTransaction.queryCompositeIndex()` performs the lookup.

### Object Lifecycle

To create a `Person`, invoke `create()` on a <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenTransaction.html'><code>PermazenTransaction</code></a> object, e.g.:

```java
    // Create a Person
    public static Person create() {
        return PermazenTransaction.getCurrent().create(Person.class);
    }
```

To delete a `Person`:

```java
person.delete();
```

The `exists()`, `delete()`, and `recreate()` methods are part of the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenObject.html'><code>PermazenObject</code></a> interface, which all generated model subclasses implement. Your classes don't have to to be declared to implement `PermazenObject`, but life is a easier if they are.

### Delete Action and Delete Cascade

In regular Java, you can't explicitly delete objects, you can only unreference them. Since they are unreferenced, there is by definition no issue with other objects still referring to them.

However, all persistence layers that support references between "objects" must decide with what to do when deleting an object which is either referenced by, or itself references, other objects that still exist.

#### Delete Action

First we consider the situation where an object is deleted, but that object still has one or more other objects referencing it. In SQL we have `ON DELETE ...` for this situation.

In Permazen, every reference field is configured with a <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/core/DeleteAction.html'><code>DeleteAction</code></a> to be taken when the referred-to object is deleted. There are four choices:

  * `EXCEPTION` - Disallow deletion of such an object; instead, throw `ReferencedObjectException`. This is the default value.
  * `DELETE` - Delete the referring object, repeating recursively as necessary. Cycles in the reference graph are handled correctly.
  * `NULLIFY` - Set the reference to null.
  * `REMOVE` - Remove the corresponding collection element (complex sub-fields only).
  * `NOTHING` - Do nothing, leaving a dangling reference; attempts to dereference the deleted object will throw a `DeletedObjectException`.

To be be guaranteed to never see any `DeletedObjectException`s, you can do the following:
  1. Avoid configuring reference fields with `DeleteAction.NOTHING`
  1. Always check `exists()` before using Java model objects acquired directly by object ID

The second requirement is inherent in the nature of persistence programming, because there is always the possibility of an object disappearing between transactions due to some intervening transaction deleting it.

#### Delete Cascade

Permazen also allows object deletion to cascade to other objects referenced by the deleted object. If so configured, these other objects will also be deleted, and the cascade will proceed recursively if needed (cycles in the graph of references are handled correctly).

See <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/PermazenField.html'><code>@PermazenField</code></a> for details on configuring the delete behavior for reference fields.

### Indexes

Given the above `Person` class with no indexes configured, if you wanted to calculate whether any `Person` having a specific age existed, you would have to write this code:

```java
    public boolean existsPersonOfAge(int age) {
        for (Person person : Person.getAll()) {
            if (person.getAge() == age)
                return true;
        }
        return false;
    }
```

Having to write that code is a _good_ thing: Permazen is exposing the underlying performance reality and forcing the developer to confront the fact that the cost of calculating this function is an iteration over every `Person` in the database. With other persistence layers such as JPA, this cost would be hidden - the number of database rows visited is decided elsewhere and completely non-obvious from looking at Java code (or generated SQL).

With a large database, such a whole database iteration could be impractically slow. At least with Permazen, it will be slow for an obvious reason, not mysteriously so. An explicit goal of Permazen is that it not be possible to have queries be horribly slow unless you write them that way yourself!

Of course this is the perfect situation for an **index** on the `age` field. Here we create one by adding `indexed = true` to the `@PermazenField` annotation:

```java
    // My age - now indexed!
    @PermazenField(indexed = true)
    public abstract int getAge();
    public abstract void setAge(int age);

    public boolean existsPersonOfAge(int age) {
        return PermazenTransaction.getCurrent().querySimpleIndex(
          Person.class, "age", Integer.class).asMap().containsKey(age);
    }
```

Now it's obvious by inspection that this query will run efficiently.

A database index on a field is just a sorted, seekable mapping from field value to the set of all objects having that value in the field.

Permazen simple indexes implement the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/index/Index.html'><code>Index</code></a> interface, which allows viewing the index as either a map from value to the set of objects with that value in the field:

```java
    public static NavigableMap<Integer, NavigableSet<Person>> queryPersonAges() {
        return PermazenTransaction.getCurrent().querySimpleIndex(Person.class,
          "age", Integer.class).asMap();
    }
```

...or as a set of (value, object) pairs:

```java
    public static NavigableSet<Tuple2<Integer, Person>> queryPersonAges() {
        return PermazenTransaction.getCurrent().querySimpleIndex(Person.class,
          "age", Integer.class).asSet();
    }
```

The `Person.class` and `Integer.class` parameters accomplish two goals: first, they provide compile-time type safety (Permazen also verifies the types at runtime). Secondly, they allow you to narrow or widen the type to suit your needs.

For example, if `HappyPerson extends Person` and you only want to find happy people of a certain age, you can do this:

```java
    public static NavigableMap<Integer, NavigableSet<HappyPerson>> queryHappyPersonAges() {
        return PermazenTransaction.getCurrent().querySimpleIndex(HappyPerson.class,
          "age", Integer.class).asMap();
    }
```

Or, suppose your schema has evolved over time and the old superclass `Mammal` which `Person` used to extend no longer exists, but you still have some leftover non-human `Mammal`'s in your database and you want to include them in the index query. Then you can do this:

```java
    public static NavigableMap<Integer, NavigableSet<PermazenObject>> queryObjectAges() {
        return PermazenTransaction.getCurrent().querySimpleIndex(PermazenObject.class,
          "age", Integer.class).asMap();
    }
```

Since your old `Mammal` class is long gone, the old `Mammal` objects will appear as <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/UntypedPermazenObject.html'><code>UntypedPermazenObject</code></a>'s. You can still access their fields by directly invoking the corresponding `PermazenTransaction` introspection methods.

<b>In all cases, Permazen guarantees type safety</b>, even in the face of arbitrary refactoring of your code over time.

Since index maps are `NavigableMap`s, you can efficiently find the minimum or maximum value, create a restricted range of values, iterate values in forward or reverse order, etc.

```java
    public static int getMaximumAge() {
        NavigableMap<Integer, NavigableSet<Person>> index = Person.queryPersonAges();
        return !index.isEmpty() ? index.lastKey() : -1;
    }
```

Since we have a `NavigableSet<Person>`, you may be wondering what sort order applies to `Person`. Permazen sorts database objects by their unique object ID (the object ID is available via `PermazenObject.getObjId()`). Object IDs are opaque 64-bit values. Newly created objects get a randomly generated value which avoids distributed database contention that would otherwise occur with an auto-increment counter.

Object ID's include an encoding of the object's type (i.e., Java model class) as a prefix. Therefore, objects of the same type sort together.

One final note: **reference fields are always indexed**; you don't need to specify this explicitly.

#### Complex Field Indexes

You can also index complex fields, by indexing the `element` sub-field of a `Set` or `List`, or the `key` or `value` sub-field of a `Map`. For example:

```java
@PermazenType
public abstract class Student implements PermazenObject {

  // Database Fields

    // The classes this student is attending
    @PermazenSetField(element = @PermazenField(indexed = true))
    public abstract Set<LectureClass> getLectureClasses();

    // This student's ranking of his/her teachers
    @PermazenListField(element = @PermazenField(indexed = true))
    public abstract List<Teacher> getTeacherRankings();

    // This student's test scores
    @PermazenMapField(key = @PermazenField(indexed = true), value = @PermazenField(indexed = true))
    public abstract Map<Test, Float> getTestScores();

  // Index Query Methods

    // Map classes to students in the class
    public static NavigableMap<LectureClass, NavigableSet<Student>> queryStudentsByLectureClass() {
        return PermazenTransaction.getCurrent().querySimpleIndex(
          Student.class, "lectureClasses", LectureClass.class).asMap();
    }

    // Map teacher to students that rank the teacher
    public static NavigableMap<Teacher, Student> queryStudentsRankings() {
        return PermazenTransaction.getCurrent().querySimpleIndex(
          Student.class, "teacherRankings", Teacher.class).asMap();
    }

    // Map tests to students who have taken the test
    public static NavigableMap<Test, NavigableSet<Student>> queryStudentsByTest() {
        return PermazenTransaction.getCurrent().querySimpleIndex(
          Student.class, "testScores.key", Test.class).asMap();
    }

    // Map tests scores to the students who got that score on some test
    public static NavigableMap<Float, NavigableSet<Student>> queryStudentsByTestScore() {
        return PermazenTransaction.getCurrent().querySimpleIndex(
          Student.class, "testScores.value", Float.class).asMap();
    }
}
```

In Permazen, reference fields are always indexed (analogous to SQL, where an index is required for foreign key constraints). So in the above example, <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/PermazenField.html'><code>@PermazenField</code></a> annotations are actually unnecessary except for `testScores.value`.

Indexes are a perfect way to provide Java access to both sides of a one-to-many, many-to-one, or many-to-many relationship without there having to actually be any redundant information: you just query the index for the "inverse" side of the relationship:

```java
@PermazenType
public abstract class User implements PermazenObject {

    // Get this user's account
    public abstract Account getAccount();
    public abstract void setAccount(Account account);
}

@PermazenType
public abstract class Account implements PermazenObject {

    // Get all users with this account
    public NavigableSet<User> getUsers() {
        return this.getTransaction().querySimpleIndex(
          User.class, "account", Account.class).asMap().get(this);
    }
}
```

Contrast with JPA, where it's possible for e.g., `parent.getChildren()` and `child.getParent()` to get out of sync. In Permazen, indexes are always up-to-date, reflecting the current transaction state.

The <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/ReferencePath.html'><code>@ReferencePath</code></a>, annotation automates index queries using reference fields.

#### Composite Indexes

Permazen also supports composite indexes. A composite index is an index on more than one field. Composite indexes are mainly useful when you need to efficiently sort on multiple fields at once:

```java
@PermazenCompositeIndex(name = "byName", fields = { "lastName", "firstName" })
@PermazenType
public abstract class Person implements PermazenObject {

    public abstract String getLastName();
    public abstract void setLastName(String lastName);

    public abstract String getFirstName();
    public abstract void setFirstName(String firstName);

    // Get Person's sorted by last name, then first name
    public static Index2<String, String, Person> queryByLastNameFirstName() {
        return PermazenTransaction.getCurrent().queryCompositeIndex(Person.class, "byName", String.class, String.class);
    }
}
```

A composite index on two fields is returned as an <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/index/Index2.html'><code>Index2</code></a>, a composite index on three fields is returned as an <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/index/Index2.html'><code>Index3</code></a>, etc.

Any higher-order index can be viewed as a lower-ordered index on any prefix of its indexed fields, e.g.:

```java
    // Maps each last name to the set of all associated first names
    public static NavigableMap<String, NavigableSet<String>> queryNamesLastFirst() {
        return Person.queryByLastNameFirstName().asIndex().asMap();
    }
```

#### Non-Unique Complex Field Indexes

The `List` element and `Map` value complex sub-fields are special, because their values are not unique to the field. In other words, the same value can appear more than once in a `List` or as a `Map` value.

Therefore, indexes on these two complex sub-fields can also be viewed as a type of composite index, where the "extra" field is the distinguishing value, i.e., the list index or map key.

For example:

```java
@PermazenType
public abstract class Student implements PermazenObject {

    // This student's ranking of his/her teachers
    public abstract List<Teacher> getTeacherRankings();

    // This student's test scores
    @PermazenMapField(value = @PermazenField(indexed = true))
    public abstract Map<Test, Float> getTestScores();

    // Map teacher to students that rank the teacher AND the coresponding rank(s)
    public static Index2<Teacher, Student, Integer> queryStudentsRankings() {
        return PermazenTransaction.getCurrent().queryListElementIndex(     // instead of querySimpleField()
          Student.class, "teacherRankings", Teacher.class);
    }

    // Map tests scores to the students who got that score on some test AND the test(s)
    public static Index2<Float, Student, Test> queryStudentsByTestScore() {
        return PermazenTransaction.getCurrent().queryMapValueIndex(        // instead of querySimpleField()
          Student.class, "testScores.value", Float.class, Test.class);
    }
}
```

### Joins

Back to our indexed `age` field, now suppose the question you need to frequently answer is not whether any person exists of a specific age, but whether a specifc `Person` has any _friend_ of a specific age.

We just need to somehow intersect the set of that `Person`'s friends with the set of people of a specified age. This is the equivalent of an SQL `INNER JOIN`. Permazen provides a clean way to do this.

First we need to make sure `friends` is declared as a `NavigableSet` (which is what it really is):

```java
    // My friends
    public abstract NavigableSet<Person> getFriends();
```

Then we just do the "join" via set intersection:

```java
    // Get all of my friends who are the specified age
    public NavigableSet<Person> getFriendOfAge(int age) {

        // Get all Person's of age 'age', whoever they are
        final NavigableSet<Person> peopleOfAge = this.queryPersonAges().get(age);
        if (peopleOfAge == null)
            return NavigableSets.<Person>empty();

        // Get all of my friends
        final NavigableSet<Person> myFriends = this.getFriends();

        // Return the intersection
        return NavigableSets.intersection(peopleOfAge, myFriends);
    }
```

Reasoning about sets and operations like intersection, union, and difference is straightforward. The <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/util/NavigableSets.html'><code>NavigableSets</code></a> utility class provides efficient methods for set intersection, union, and difference. The sets must have comparable elements and a consistent sort order for those elements (this property is what allows the intersection operation to be efficient). Permazen provides this consistent ordering for you in all of its returned sets.

### Reference Paths

In Permazen reference fields, including sub-fields of a collection field, are always indexed. Therefore, unlike in normal Java programming where you can only follow a reference in the forward direction, we can efficiently go in either direction. Use normal Java dereferencing for the forward direction, and `querySimpleIndex()` for the inverse direction:

```java
    // Who considers me a friend?
    public Set<Person> whoConsidersMeAFriend() {
        return this.getTransaction().querySimpleIndex(
          Person.class, "friends", Person.class).get(this);
    }
```

Permazen defines a **reference path** as a sequence of steps through reference fields from some set of starting objects to a set of target objects; see <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/ReferencePath.html'><code>ReferencePath</code></a>. Permazen also provides <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenTransaction.html'><code>PermazenTransaction.followReferencePath()</code></a> and <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/PermazenTransaction.html'><code>PermazenTransaction.invertReferencePath()</code></a> convenience methods:

```java
    // Who considers any of my friends a friend-of-a-friend?
    public Set<Person> whoConsidersAnyOfMyFriendsAFriendOfAFriend() {
        final PermazenTransaction jtx = this.getTransaction();
        final ReferencePath path = jtx.getPermazen().parseReferencePath(
          Person.class, "friend->friend", false);
        return jtx.invertReferencePath(path, this.getFriends());
    }
```

When traversing reference paths, Permazen eliminates duplicates (caused by multiple routes to the same destination) as soon as possible. However, there's no magic surrounding how reference paths are followed. If you're not careful, you can create a combinatorial explosion when there is a high degree of fan-in.

Reference paths are the basis of the `@OnChange` annotation, described below.

### Detached Transactions

Permazen transactions can be thought of as containers for the state of objects. As with any other transactional database, when the transaction closes that state is no longer available.

In the case of JPA, some state may be available after a transaction (detached objects), but exactly which state is often difficult to control or determine.

To allow you to keep a "snapshot" of some portion of the transaction state after that transaction has closed, and be able to specify exactly how much information to "snapshot", Permazen provides <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/DetachedPermazenTransaction.html'>detached transactions</a>. Detached transactions are independent, in-memory transactions that persist as long as you keep a reference to them.

Detached transactions are initially empty; you can copy objects between any two transactions (of either kind) using the `PermazenObject` methods `copyIn()` and `copyOut()`. These methods allow you to specify precisely how much information you want to copy, either as a cascade name, or by explicitly providing an `Iterable` containing the objects to copy. When copying data between transactions, the copies are performed efficiently at the key/value level, and cycles in the graph of object references are handled correctly.

Unlike in JPA, where detached objects are just plain objects, a detached transaction is a fully functional transaction and supports all Permazen features such as index queries, reference inversion, validation, change notification, etc. As a result, your code works the same either way.

Detached transactions make a perfect foundation for user interface presentation models. You can create multiple independent detached transactions if needed and keep them around as long as you like. The only thing you can't do with a detached transaction is `commit()` it.

#### Copying Data to/from Transactions

As mentioned above, the `PermazenObject.copyIn()` and `PermazenObject.copyOut()` methods can be used to copy individual objects between transactions. However, you often need to copy multiple objects related to each other by references.

The easy way to do that is using **reference cascades**. In short, you can configure any reference to be part of one or more defined cascades. The methods `PermazenObject.copyIn()` and `PermazenObject.copyOut()` can then be used to copy not only the target object, but all objects reachable through the specified cascade. Cascades can flow through reference fields in either the forward or reverse direction, and reference cycles are handled properly.

cascades are described in detail in the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/PermazenField.html'>`@PermazenField`</a> Javadoc.

#### Serializing Data using Detached Transactions

Detached transactions are also easy to serialize, send to a remote host, and deserialize - they are just a bunch of key/value pairs. When decoded, the recipient gets an object-level view of the data, can query indexes normally, etc. And if the sender and recipient are running different versions of the application, the normal Permazen schema update semantics automatically handle any required schema migrations. Use `Permazen.createDetachedTransaction()` to create a detached transaction around decoded key/value data.

The <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/kv/util/KeyListEncoder.html'>`KeyListEncoder`</a> class has `readPairs()` and `writePairs()` methods for (de)serializing a key/value store. Also see the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/spring/package-summary.html'>`io.permazen.spring`</a> package for various Spring `MessageConverter` implementations.

### Storage IDs

Underneath the covers, every Permazen model class, field, and composite index has a unique **storage ID**. Internally, database identity and overall schema structure are defined by storage ID's, not names. The storage ID's, in encoded form, are used to prefix keys in the underlying key/value store.

In other words, storage IDs provide a level of indirection between your Java code and database identity, allowing your Java code to change more freely while also providing a flexible, controlled and well-defined way to update database contents (if necessary) when the schema does change. See [Schema Management](#schema-management) for more info on schema updates.

Unless you specify them explicitly, Permazen will auto-generate storage ID's for you by hashing the name of the class, field, or composite index. So you normally do not need to bother with storage ID's.

## Indexing and Detecting Changes

### Indexing in the General Sense

A database _index_ is just a special case of _derived information that is kept up to date automatically for you by the database_.

The key benefits of using database indexes are:
  * Much better performance - usually constant time queries of the indexed information
  * The derived information is kept up-to-date automatically
  * The database hides all the implementation details, keeping your application logic clean

With Permazen you can easily build your own arbitrary indexes, based on any derived information, that also satisfy these criteria.

Traditionally, in general this is hard part because it means tracking down all the places in your code that could possibly modify the information from which your index is derived and adding hooks in all those places. Permazen makes solving this problem much easier.

With traditional databases, sometimes you can make it work when the information is all contained in one object: then you can add intercept/update code into the setter methods of all the fields that affect the derived information. This extra code effectively serves as a trap for change notification, where it then updates the derived information.

Or if you're lucky, your derived information matches an SQL built-in aggregate function like `MAX()` for which SQL databases often have built-in functions. Often these built-in functions rely on "secret" internal indexes that make the function fast. But even if so, that hack only works when your query runs `MAX()` over the entire table.

Thinking more generally, what if your "index" is derived for many objects, possibly ones that are far away from each other? Suppose for example you need to be able to efficiently calculate the average age of _all the friends_ of any `Person`. There's no way in SQL to tell the database to keep an index of the average age of each `Person`'s friends, and an SQL `AVG()` query will need to iterate through all the friends to calculate the average. With today's huge datasets, iterating through every element of a collection may not be an option. So you have to construct and maintain this index yourself.

This is an important subtlety that affects scaling applications written using SQL databases: if what you want to index can't be indexed by a capability built-in to the database, but your dataset is too large to _not_ index the information you need, then suddenly you have "index" logic spamming your Java codebase.

In our present example, you would have to track down any code that either (a) alters the age of a `Person` (and then figure out who that `Person` is a friend of), or (b) changes any `Person`'s set of friends. But clearly the logic for maintaining a database index, which is nothing but derived information, belongs at the data layer, not the service or business layer.

### `@OnChange`

With Permazen, you can index virtually anything, based on any reachable information, using the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/OnChange.html'><code>@OnChange</code></a> annotation. The `@OnChange` annotation allows you to monitor arbitrarily distant changes by specifying the reference path to the change you want to monitor.

To maintain an index in Permazen:
  1. Detect relevant changes via `@OnChange`-annotated methods
  1. Update the derived information when a change occurs

Most importantly for maintainability, the code that implements #1 and #2 above can all live in one Java class.

In the example below, we monitor for changes in our set of friends and their ages, and update the average age automatically. This works no matter how the age is modified or where else those changes might be made in your codebase.
We keep all the code to maintain our custom "friends' average age" index in one place where it belongs - in the data object.

```java

// Public methods

  // Get my friends' average age - value is always up to date!
  public double getFriendsAverageAge() {
      return (double)this.getFriendsAgeSum() / this.getNumFriends().get();
  }

// Internal methods

  // Keep track of how many friends I have (without locking!)
  protected abstract Counter getNumFriends();

  // Keep track of the sum of my friends' ages (could also use a Counter here...)
  protected abstract long getFriendsAgeSum();
  protected abstract void setFriendsAgeSum(long ageSum);

  // Notify me when any of my friend's ages changes
  @OnChange(path = "friends", value = "age")
  private boolean onFriendAgeChange(SimpleFieldChange<Person, Integer> change) {
      this.setFriendsAgeSum(this.getFriendsAgeSum() - change.getOldValue() + change.getNewValue());
  }

  // Notify me when a friend is added
  @OnChange("friends")
  private boolean onFriendsAdd(SetFieldAdd<Person, Person> change) {
      this.setFriendsAgeSum(this.getFriendsAgeSum() + change.getElement().getAge());
      this.getNumFriends().adjust(1);
  }

  // Notify me when a friend is removed
  @OnChange("friends")
  private boolean onFriendsRemove(SetFieldRemove<Person, Person> change) {
      this.setFriendsAgeSum(this.getFriendsAgeSum() - change.getElement().getAge());
      this.getNumFriends().adjust(-1);
  }

  // Notify me when friends is cleared
  @OnChange("friends")
  private boolean onFriendsClear(SetFieldClear<Person> change) {
      this.getNumFriends().set(0);
      this.setFriendsAgeSum(0);
  }
```

This index is maintained as efficiently as possible: we are notified only when a meaningful change occurs, and the update is incremental (constant time) and immediate.

The average age is a simple example, but the indexed information can be arbitrary, e.g., the sum of your friends ages modulo 23, or whatever.

By the way, Permazen does not notify for "changes" that don't actually change anything, such as `person.setAge(21)` when the age equals `21`, or `person.getFriends().add(friend)` when `friend` is already in the set. Also, each object is only notified once about any particular change, even if the change is visible through multiple different routes through the reference path (this would necessarily involve a collection field somewhere on the path).

Of course, `@OnChange` notifications are handy for lots of other purposes besides custom indexes. For example, you might want to monitor some condition involving several related objects and generate an alert, etc. `@OnChange` notifications are also handy for validation scenarios involving distant dependencies (see [Validation](#validation)).

#### Calculating Sizes

Notice in the example we are tracking the size of the `friends` set manually. Why not just use `this.getFriends().size()`?

In Permazen invoking `size()` on a `Set` or `Map` requires an _O(n)_ time interation through the collection, which for very large collections can be a slow operation (invoking `size()` on a list is constant time, because list elements are explicitly indexed; lists have performance characteristics similar to `ArrayList`).

This may seem dumb - why not just keep track of the size? There is an important reason: allowing for reduced contention in distributed databases.

Imagine a database with many distributed nodes on the network, and on each node an application is rapidly adding new objects to some `Set`. If Permazen maintained a hidden `size` field with each collection, then that field would have to be updated with each insert, and therefore would be highly contended (i.e., causing a bottleneck), causing the database to be slow. Without it, however, the set elements can be added concurrently without conflict.

Permazen leaves it up to you whether the size of a collection should be explicitly maintained. After all, the size of a collection is just another type of index (derived information).

To support such usage, Permazen provides the `Counter` field type, which holds a `long` value and can be mutated via addition/subtraction without actually reading the value; on many key/value stores, this operation can be performed entirely without locking.

### Lifecycle Notifications

Permazen provides notifications whenever a database object is created or deleted via the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/OnCreate.html'><code>@OnCreate</code></a> and <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/OnDelete.html'><code>@OnDelete</code></a> annotations:

```java
@OnCreate
private void gotCreated() {
    System.out.println("Hello world");
}

@OnDelete
private void gotDeleted() {
    System.out.println("Goodbye world");
}
```

Note that `@OnCreate` is not the same event as object construction. For example, a deleted object can be `recreate()`d, in which case `@OnCreate` will be invoked again but no Java construtor will be invoked because the representative Java object already exists.

## Schema Management

Traditional SQL databases provide no explicit support for managing schema changes. This used to be OK when you had a single application server running on a single database, and it was small enough that running a few `ALTER TABLE` statements after a restart was relatively quick.

Today, however, not only are the data sets too large for schema changes that lock an entire table, it's often not acceptable to bring down all of the application servers at the same time, even if you _could_ upgrade them all quickly. Instead, a rolling upgrade is required, where during the upgrade period different application servers will be running different versions of the software. Therefore, at some point you are going to have two different versions of your application running on two different nodes, both reading from and writing to the same database, but expecting to see and use different schemas. This situation presents obvious challenges and few databases provide any real solution.

Some NoSQL databases duck this question by being "schemaless", which really means "the schema is your problem, not mine". Other databases support the notion of an object version, but leave the rest to the application developer.

An important goal of Permazen is to provide a first class solution to this problem by providing explicit support to the application for schema maintenance and migration. In addition, the code for handling schema migration should live only in the data layer and not pollute the rest of the application. And finally, as always Java type safety should never be violated.

This support has several aspects.

### Schema Tracking

Permazen databases have an explicit notion of a **schema**. Each schema version has a unique **schema ID**, which is a hash over the data model. A schema model consists of a set of object types, the fields in those object types, and any associated composite indexes.

Schemas are represented by <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/schema/SchemaModel.html'><code>SchemaModel</code></a> objects. This object type has an XML representation which is used to serialize the schema into the database. Normally, you don't need to mess with `SchemaModel`s - they are generated for you from your annotated classes and handled automatically. But methods exist to allow you to access and introspect the current and all previously recorded database schemas if necessary.

Permazen allows arbitrary changes between schema versions an can keep track of multiple schemas versions existing in the same database.

### Object Versions

In addition to tracking the schemas, Permazen also records with each object the schema according to which the object is encoded. This tells us what fields are part of that particular object.

So now imagine two different application servers talking to the same database, but using two different schema versions. If they are both creating objects, then the database might contain objects of the same object type but having different versions and therefore containing different fields.

Here is what happens when an object with version X is read by the application server using schema version Y:

  1. The object is automatically migraged from schema version X to schema version Y:
     - Newly removed fields are removed (pending step #2)
     - Newly added fields are added and initialized to their default values
     - Any associated indexes are updated as necessary
  1. For simple fields that have changed type, the configured <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/PermazenField.html'><code>@PermazenField.upgradeConversion()</code></a> policies are applied.
  1. Any <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/annotation/OnVersionChange.html'><code>@OnVersionChange</code></a>-annotated methods in the affected object are invoked, with these parameters:
     - The old schema ID
     - The new schema ID
     - A `Map<String, Object>` containing all of the old field values indexed by name

So the `@OnVersionChange` notification allows the object to handle the upgrade in a controlled manner.

In practice, it's usually simplest to completely ignore schema ID's. In your schema migration logic, just use the presence or absence of fields in `oldValues` to determine what migration work needs to be done:

```java
@OnVersionChange
private void applySchemaChanges(Map<String, Object> oldValues) {
    if (!oldValues.containsKey("balance"))      // at some point we added a new field "balance"
        this.setBalance(DEFAULT_BALANCE);
    if (oldValues.containsKey("fullName")) {    // we replaced "fullName" with "lastName" & "firstName"
        final String fullName = (String)oldValues.get("fullName");
        if (fullName != null) {
            final int comma = fullName.indexOf(',');
            this.setLastName(comma == -1 ? null : fullName.substring(0, comma));
            this.setFirstName(fullName.substring(comma + 1).trim());
        }
    }
    // ...etc
}
```

Objects are themselves indexed by schema; you can access this index via `PermazenTransaction.querySchemaIndex()`. This makes it easy to implement a one time process that proactively visits every object that needs to be upgraded.

### Schema Migration

The astue reader may notice that in a "no downtime" world, even adding the above `@OnVersionChange` handler is insufficient. That's because _backward_ migration may also occur, for example, when you have upgraded some (but not all) of your servers to release 2.0, and a yet-to-be-upgraded release 1.0 server needs to read an object written by an already-upgraded release 2.0 server. If the forward migration destroys data, then version 1.0 servers can have a problem.

The combination of multiple nodes, no application downtime, and incremental upgrades involving incompatible schemas makes things tricky indeed.

The answer is a multi-step migration process. First, create an intermediate software release 1.5 that understands both schema versions and can migrate in either direction. Then roll out the 1.5 upgrade to all machines. Finally, remove the backward migration logic in 2.0 and roll it out.

## Validation

Permazen supports automatic incremental verification of JSR 303 validation constraints. By "incremental" we mean only those objects containing a field that has actually changed are (re)validated. Each time an object field is changed, the object is added to an internal validation queue (if not already on it). The validation queue is processed automatically on `commit()`, and if validation fails, a `ValidationException` is thrown.

What is described above is the same as supplied by e.g., JPA. However, Permazen also adds a few additional useful features.

  * You can manually add any object to the validation queue by invoking `revalidate()` on that object.
  * You can trigger processing of the validation queue at any time via `PermazenTransaction.validate()`, or empty the queue via `PermazenTransaction.resetValidationQueue()`
  * You can supply custom validation logic by annotating a method with `@Validate`. All such methods will be invoked when the object is validated.
  * Combining `@Validate` with `@OnChange` allows you to validate complex, multi-object constraints (see below)

Note that Permazen validates on a per-object basis. Therefore, the `@Valid` constraint, which causes validation to recurse through reference(s) to other objects, is redundant and rarely needed. Instead, ensure each individual object is added to the validation queue as necessary when changed.

### Configuring Validation

When creating a new Permazen transaction, you specify the `ValidationMode` for the transaction. The default is `AUTOMATIC` which gives the behavior described above. The available options are:
  * `DISABLED` - no validation will be performed, even if you invoke `PermazenTransaction.validate()` explicitly
  * `MANUAL` - validation is only performed when you invoke `PermazenTransaction.validate()` explicitly; changes to fields with JSR 303 annotations do _not_ enqueue the object for validation
  * `AUTOMATIC` - validation is performed when you invoke `PermazenTransaction.validate()` explicitly, and automatically on `commit()`; changes to fields with JSR 303 annotations automatically enqueue the object for validation

### Complex Validation

Although `javax.validation.constraints` provides many handy validation constraints, there are often cases that require validation of more complex constraints that depend on more than one field, or even multiple objects at the same time.

For example, suppose each `Person` may have both `friends` and `enemies` and you have a constraint that says nobody can be both a friend and an enemy. This kind of constraint is difficult to handle efficiently with traditional ORM solutions.

With Permazen, this is easy to do by following these steps:
  1. Add a `@Validate`-annotated method that checks the constraint
  1. Detect relevant changes via `@OnChange` and enqueue for validation

Here's an example:

```java
@OnChange("friends")
private boolean onFriendsChange(SetFieldChange<Person> change) {
    this.revalidate();
}

@OnChange("enemies")
private boolean onEnemiesChange(SetFieldChange<Person> change) {
    this.revalidate();
}

@Validate
private void checkForFrenemies() {
    if (!NavigableSets.intersection(this.getFriends(), this.getEnemies()).isEmpty())
        throw new ValidationException(this, "we don't allow frenemies");
}
```

An important point here is that the validation constraint is only checked when required, i.e., when there is a change to `friends` or `enemies`.

### Uniqueness Constraints

In addition to JSR 303 validation and the `@Validate` annnotation, Permazen also supports validation of uniqueness constraints on simple fields. These constraints verify that each object's value in some field is unique among all objects containing that field. Fields with uniqueness constraints must be indexed.

For example, this code would ensure all usernames were unique:

```java
@PermazenType
public abstract class User implements PermazenObject {

    @PermazenField(indexed = true, unique = true)
    public abstract String getUsername();
    public abstract void setUsername(String username);
}
```

#### Excluded Values

Often there is a special value or two that you want to exclude from a uniqueness constraint, for example null values, or a value of zero. Permazen gives you complete flexibility using the `uniqueExcludes()` property.

For example:

```java
@PermazenField(indexed = true, unique = true, uniqueExcludes = @Values({ "Infinity", "-Infinity", "NaN" }))
public abstract float getPriority();
public abstract void setPriority(float priority);
```

## Spring Integration

Permazen includes support for use with the <a href='http://projects.spring.io/spring-framework/'>Spring Framework</a>, including a <a href='http://docs.spring.io/spring/docs/current/javadoc-api/?org/springframework/transaction/PlatformTransactionManager.html'><code>PlatformTransactionManager</code></a> that integrates with Spring's <a href='http://docs.spring.io/spring/docs/current/javadoc-api/?org/springframework/transaction/annotation/Transactional.html'><code>@Transactional</code></a> annotation.

See the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/spring/package-summary.html'>API Javadocs</a> for more info.

## Command Line Interface

Permazen includes a command line interface (CLI) program just like most databases do. However, Permazen's CLI can parse Java expressions, allowing you to work in your data's natural language.

The Permazen CLI has these features:
* Database maintenance commands
* Schema inspection and management
* XML import/export
* Include your own custom CLI commands, defined by annotated classes on the classpath
* Command line history searching and editing (provided via <a href='https://github.com/jline/jline2'>JLine</a>)
* JShell integration

**[Under Construction]**

## Vaadin GUI

**[Under Construction]**

## Core Database Layer

Permazen is implemented in two distinct layers: the upper "Permazen" layer, which is the layer you normally work with, and the "core API" layer, which is independent of the Java language. Think of the Permazen layer as the "object" layer and the core API layer as the "data" layer. This separation is critical for maintaining rigorous data integrity in the database itself, while also allowing complete flexibility at the Java level.

This section gives an overview of the core API layer. Normally the core API can be ignored; instead, you should only ever need to think in Java. However, an understanding of the core API layer can elucidate how Permazen works. See the <a href='http://permazen.github.io/permazen/site/apidocs/io/permazen/core/package-summary.html'>core API Javadoc</a> for implementation details.

The core API layer has its own notion of schema, objects, data types, references, etc., which mostly models Java but has a few important differences. In particular, core API "objects" are really just "structures", and references and `enum` types are handled differently.

The core database layer has the following notions:
* **Schema**
  * Has a **Schema ID** which is a unique hash string
  * Includes a collection of **object types**
* **Object Type**
  * Identified by a name that's unique in the schema
  * Includes a collection of **fields**
* **Object**
  * Objects have an associated object type
  * Objects have an associated schema
* **Field**
  * Is either **simple**, **complex**, or **counter**
  * Identified by a name that's unique in the object type
* **Simple Field**
  * Holds an atomic, sortable value like `int` or `Date`
  * Primitive types are supported
  * Non-primitive types may be null
  * May optionally be **indexed**
* **Reference Field**
  * A special simple field that holds a reference to an object
  * Always indexed
* **Complex Field**
  * A Set, List, or Map
  * Complex fields have one or more **sub-fields**, which are simple fields
  * A complex field may not be itself indexed, but any of its simple sub-field(s) may be
* **Counter Field**
  * Optimized for lock-free add/subtract updates
  * Does not support indexing or `@OnChange`
* **Composite Indexe**
  * An index on two or more simple fields

Object types, fields, and indexes are assigned a unique **storage ID** which is used for encoding key/value pairs.

See <a href="https://github.com/permazen/permazen/blob/master/LAYOUT.md">LAYOUT.md</a> for details.
