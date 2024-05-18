## The Big Picture

First, here's a high level view of what's required to get Permazen up and running.

**Define your model classes**

Model classes are normal Java interfaces, abstract classes, or POJO's with the `@PermazenType` annotation.

Database fields are automatically created for any abstract getter methods. To include a non-abstract method, or to override the default configuration for a field (e.g., to index it), add the `@PermazenField` annotation.

**Choose a key/value Store**

The key/value layer is completely independent of the higher layers. Instances must be `start()`ed before use and should be `stop()`ed when you're done.

**Construct a `Permazen` instance**

See example below for how to use `PermazenFactory` to specify your key/value store, model classes, and other options.

## Demonstration

**Under construction**

## Installation

See [Downloads](https://github.com/permazen/permazen/wiki/Downloads) for how to include Permazen in your build.

## Configuration

Creating and configuring a Permazen database requires these steps:
  1. Configure your underlying key/value store
  1. Gather your Java model classes
  1. Create a `Permazen` instance

Here's some sample code using Spring:

```java
    @Bean
    public KVDatabase kvDatabase() {
        final AtomicArrayKVStore kv = new AtomicArrayKVStore();
        kv.setDirectory(new File("/tmp/kv"));
        final ArrayKVDatabase kvdb = new ArrayKVDatabase();
        kvdb.setKVStore(kv);
        return kvdb;
    }

    @Bean
    public Database coreDatabase(KVDatabase kvdb) {
        return new Database(kvdb);
    }

    @Bean
    public Permazen permazen(Environment env, Database db) throws IOException {

        // Scan for database model classes
        final ClassLoader loader = Thread.currentThread().getContextClassLoader();
        final PermazenClassScanner scanner = new PermazenClassScanner(loader, true, env);
        final Set<Class<?>> modelClasses = scanner.scanForClasses("com.example.dbmodel")
          .stream()
          .map(className -> {
            try {
                return Class.forName(className, false, loader);
            } catch (ClassNotFoundException e) {
                throw new RuntimeException(e);
            }
          })
          .collect(Collectors.toSet());

        // Create database
        return PermazenConfig.builder()
          .modelClasses(modelClasses)
          .database(db)
          .build()
          .newPermazen();
    }

    @Bean
    public PermazenTransactionManager transactionManager(Permazen permazen) {
        final PermazenTransactionManager transactionManager = new PermazenTransactionManager();
        transactionManager.setPermazen(permazen);
        AnnotationTransactionAspect.aspectOf().setTransactionManager(transactionManager);   // set default tx manaager
        return transactionManager;
    }
```

## Creating Transactions

Once you have a `Permazen` instance, you can create and commit transactions manually:

```java
    final PermazenTransaction ptx = pdb.createTransaction(true, ValidationMode.AUTOMATIC);
    PermazenTransaction.setCurrent(ptx);
    try {
        // Do work here ...
        tx.commit();
    } finally {
        tx.rollback();        // this is always safe to invoke, even if commit() succeeded
        PermazenTransaction.setCurrent(null);
    }
```

Transactions should always be either `commit()`ed or `rollback()`ed, otherwise you create a resource leak (exactly what "resource" is leaked is a function of the underlying key/value database). The simplest way to ensure this is by using `try { ... } finally { ... }` as shown above.

When using the Spring transaction manager, this can be simplified:

```java
    @Transactional
    public void doSomething() {
        // Do work here ...
    }
```

## Retrying Transactions

Most databases will throw an exception if they detect a deadlock or unresolvable lock conflict. For example, MySQL users may be familiar with this error message: "Deadlock found when trying to get lock; try restarting transaction".

In these cases, the user is expected to retry the transaction. This has a few of important implications:

  * For some databases (e.g., distributed ones) a retry exception thrown from <code>commit()</code> may occur even though the transaction was successfully committed
    * Therefore, transaction operations should be idempotent with respect to the data in the database
    * In particular, any transaction that adds new data should be able to detect if the data has already been added
  * If a transaction has any side-effects, such as firing off an email or modifying in-memory object state, they should be performed in a transaction callback so they aren't accidentally duplicated
    * In Permazen, register a <a href="http://permazen.github.io/permazen/site/apidocs/io/permazen/core/Transaction.Callback.html"><code>Transaction.Callback</code></a> on the underlying core API transaction available via <a href="http://permazen.github.io/permazen/site/apidocs/io/permazen/core/Transaction.html"><code>PermazenTransaction.getCurrent().getTransaction()</code></a>
    * If you're using Spring, you can use the <a href='http://docs.spring.io/spring/docs/current/javadoc-api/index.html?org/springframework/transaction/support/TransactionSynchronizationManager.html'><code>TransactionSynchronizationManager</code></a>

In the case of `Permazen`, retryable exceptions from the underlying database are wrapped in `RetryTransactionException`; the Permazen Spring transaction manager converts this into a `PessimisticLockingFailureException`.

For Spring users, the [DellRoad Stuff](https://github.com/archiecobbs/dellroad-stuff/) library provides the [@RetryTransaction](http://archiecobbs.github.io/dellroad-stuff/site/apidocs/index.html?org/dellroad/stuff/spring/RetryTransaction.html) annotation that automatically retries transactions:

```java
    @RetryTransaction
    @Transactional
    public void doSomething() {
        // Do work here ...
    }
```

Also see [Spring Retry](http://docs.spring.io/spring-batch/trunk/reference/html/retry.html) which does the same thing.

## Hello World

Here's a complete example using normal Java code that uses a flat file `permazen-data.xml` for persistence:

```java
import java.io.File;
import java.util.Arrays;
import java.util.Collections;
import java.util.NavigableSet;
import java.util.NavigableMap;
import java.util.Set;
import java.util.stream.Stream;
 
import io.permazen.PermazenObject;
import io.permazen.Permazen;
import io.permazen.PermazenConfig;
import io.permazen.PermazenTransaction;
import io.permazen.ValidationMode;
import io.permazen.annotation.PermazenType;
import io.permazen.annotation.PermazenField;
import io.permazen.annotation.ReferencePath;
import io.permazen.core.Database;
import io.permazen.kv.RetryTransactionException;
import io.permazen.kv.simple.XMLKVDatabase;
 
public class PermazenExample {
    
    public static void main(String[] args) throws Exception {
        
        // Create and start underlying database
        final XMLKVDatabase kvdb = new XMLKVDatabase(new File("permazen-data.xml"));
        kvdb.start();
        
        // Create core API and Permazen databases on top of it
        final Permazen pdb = PermazenConfig.builder()
          .modelClasses(Person.class)
          .database(new Database(kvdb))
          .build()
          .newPermazen();
        
        // Write to database
        doInTransaction(pdb, () -> {
            
            System.out.println("\n*** Writing database...");
            
            Person fred = Person.create();
            Person joe = Person.create();
            Person sally = Person.create();
            
            fred.setName("Fred");
            fred.setAge(25);
            
            joe.setName("Joe");
            joe.setAge(35);
            
            sally.setName("Sally");
            sally.setAge(45);
            
            fred.getFriends().add(joe);
            fred.getFriends().add(sally);
            
            joe.getFriends().add(sally);
            
            sally.getFriends().add(fred);
        });
        
        // Read from database
        doInTransaction(pdb, () -> {
            
            System.out.println("\n*** Showing all people...");
            Person.getAll().forEach(System.out::println);
            
            System.out.println("\n*** Showing people older than Joe...");
            Person joe = Person.getAll().stream()
              .filter(p -> p.getName().equals("Joe"))
              .findAny()
              .get();
            joe.getPeopleOlderThan().forEach(System.out::println);
        });
        
        // Stop underlying database
        kvdb.stop();
    }
    
    public static void doInTransaction(Permazen pdb, Runnable action) {
        int numTries = 0;
        while (true) {
            final PermazenTransaction ptx = pdb.createTransaction(ValidationMode.AUTOMATIC);
            PermazenTransaction.setCurrent(ptx);
            try {
                action.run();
                ptx.commit();
                return;
            } catch (RetryTransactionException e) {
                if (numTries++ == 3)
                    throw e;
                continue;
            } finally {
                ptx.rollback();
                PermazenTransaction.setCurrent(null);
            }
        }
    }
    
// Model Classes
    
    @PermazenType
    public abstract static class Person implements PermazenObject {
        
        // My age
        @PermazenField(indexed = true)
        public abstract int getAge();
        public abstract void setAge(int age);
        
        // My name
        public abstract String getName();
        public abstract void setName(String name);
        
        // My friends
        public abstract NavigableSet<Person> getFriends();
        
        // Inverse of friends
        @ReferencePath("<-Person.friends")
        public abstract NavigableSet<Person> getFriendsToMe();
        
        // Query index on "age" field
        public NavigableMap<Integer, NavigableSet<Person>> queryByAge() {
            return this.getPermazenTransaction().querySimpleIndex(Person.class, "age", Integer.class).asMap();
        }
        
        // Get everyone older than me
        public Stream<Person> getPeopleOlderThan() {
            return this.queryByAge()
             .tailMap(this.getAge(), false)
             .values()
             .stream()
             .flatMap(NavigableSet::stream);
        }
        
        @Override
        public String toString() {
            final StringBuilder buf = new StringBuilder();
            buf.append("Person (id " + this.getObjId() + ")\n");
            buf.append("  Name: " + this.getName() + "\n");
            buf.append("  Age: " + this.getAge() + "\n");
            buf.append("  ->Friends of " + this.getName() + ":");
            for (Person friend : this.getFriends())
                buf.append(" " + friend.getName());
            buf.append("\n");
            buf.append("  <-Friends with " + this.getName() + ":");
            for (Person reverseFriend : this.getFriendsToMe())
                buf.append(" " + reverseFriend.getName());
            buf.append("\n");
            return buf.toString().trim();
        }
        
        public static Person create() {
            return PermazenTransaction.getCurrent().create(Person.class);
        }
        
        public static NavigableSet<Person> getAll() {
            return PermazenTransaction.getCurrent().getAll(Person.class);
        }
    }
}
```

and sample output:
```
INFO: file "permazen-data.xml" not found and no initial content is configured; creating new, empty database

*** Writing database...

*** Showing all people...
Person (id 013af04ec6293991)
  Name: Joe
  Age: 35
  ->Friends of Joe: Sally
  <-Friends with Joe: Fred
Person (id 0173254f79ee558b)
  Name: Fred
  Age: 25
  ->Friends of Fred: Joe Sally
  <-Friends with Fred: Sally
Person (id 01ca280d90c954ac)
  Name: Sally
  Age: 45
  ->Friends of Sally: Fred
  <-Friends with Sally: Joe Fred

*** Showing people older than Joe...
Person (id 01ca280d90c954ac)
  Name: Sally
  Age: 45
  ->Friends of Sally: Fred
  <-Friends with Sally: Joe Fred
```
