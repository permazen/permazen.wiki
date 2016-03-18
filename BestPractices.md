This documents some "best practices" and useful tricks when using JSimpleDB.

## Static Methods for Queries

Instead of having a DAO (data access objects) layer, just put your query methods directly into your data model classes.

For example,

```java
@JSimpleClass
public abstract class User implements JObject {

  // Fields

    // Get this user's username
    @JField(indexed = true, unique = true)
    @NotNull
    public abstract String getUsername();
    public abstract void setUsername(String username);

  // "DAO" methods

    // Get all users
    public static NavigableSet<User> getAll() {
        return JTransaction.getCurrent().getAll(User.class);
    }

    // Create new user
    public static User create() {
        return JTransaction.getCurrent().create(User.class);
    }

    // Find user by username
    public static User getByUsername(String username) {
        final NavigableSet<User> users = JTransaction.getCurrent().queryIndex(
          String.class, "username", User.class).get(username);
        return users != null ? users.first() : null;
    }
}
```

## Singletons

Often a singleton database instance is needed.

This is easy; here's an example:

```java
@JSimpleClass
public abstract class Config {

    /**
     * Get the singleton instance.
     */
    public static Config getInstance() {
        final NavigableSet<Config> set = JTransaction.getCurrent().getAll(Config.class);
        try {
            return set.first();
        } catch (NoSuchElementException e) {
            return JTransaction.getCurrent().create(Config.class);
        }
    }

    ...
}
```

## Transaction Retries

JSimpleDB key/value stores are permitted to throw `RetryTransactionException`s in cases of conflicts, optimistic lock failure, etc. Therefore, code must be prepared to retry. The easiest way to do this is with the `@RetryTranasaction` annotation from dellroad-stuff, e.g.:

```java
@RetryTranasaction
@Transactional
public void doWhatever() {
    ...
}
```

In addition, for some key/value stores, a `RetryTransactionException` can mean that the transaction may have actually succeeded (this scenario is inevitable with distributed databases). Therefore, transactions must be written so as to be idempotent. Often this is already the case (e.g., creating a new user where the username must be unique), but in cases where it's not, the `java.util.UUID` class can be used make things idempotent:

```java
@JSimpleClass
public abstract class AccountCharge {

    public abstract String getUsername();
    public abstract void setUsername(String username);

    public float getAmount();
    public float setAmount(float amount);

    // Added to ensure idempotency
    public UUID getUUID();
    public UUID setUUID(UUID amount);

    /**
     * Charge user the given amount.
     */
    public static void charge(String username, float amount) {
        this.charge(username, amount, UUID.randomUUID());
    }

    @RetryTranasaction
    @Transactional
    private static void charge(String username, float amount, UUID uuid) {

        // Ensure we don't add the same charge twice
        if (JTransction.getCurrent().getAll(AccountCharge.class)
          .stream().anyMatch(charge -> charge.getUUID().equals(uuid)))
            return;                      // we already added it, bail out!

        // Add new charge
        final AccountCharge charge = JTransction.getCurrent().create(AccountCharge.class);
        charge.setUsername(username);
        charge.setAmount(amount);
        charge.setUUID(uuid);
    }

    ...
}
```

## Notifications via Key Watches

JSimpleDB supports a lock-free `Counter` data type. This means that multiple transactions can adjust the counter value without creating conflicts.

Aside from the obvious use case of counting things, `Counter` fields are also useful when combined with *key watches* as a way to implement automated notifications.

Key watches are an optional feature supported at the key/value layer. Creating a key watch generates a `Future` that fires when the value associated with the specified key is changed by some committed transaction. If you watch the key associated with a `Counter` field, you can then increment the `Counter` field to trigger a notification to all listeners watching the key.

When used with distributed key/value stores like `RaftKVDatabase` this can function as an efficient inter-node notification mechanism. For example, by creating an "inbox" and "outbox" queue for each node in the cluster, you get efficient exactly-once message passing semantics.

The power of notifications is enhanced when combined with `@OnChange` methods. Notifications can be generated based on arbitrarily complex database state changes.

For example, suppose a manager wants to be notified whenever the average salary of all of his direct reports exceeds his own salary so he can ask for a raise:

```java
@JSimpleClass
public class Employee implements JObjecgt {

  // Fields

    // My salary
    public abstract int getSalary();
    public abstract void setSalary(int salary);

    // My direct reports
    public abstract Set<Employee> getReports();

    // Counter to be watched for raise needed notifications
    public abstract Counter getRaiseNeededNotification();

  // Salary monitoring

    // Get a Future to watch for when I need a raise
    public Future<Void> getRaiseNeededFuture() {
      final JTransaction jtx = this.getTransaction();
      final byte[] key = jtx.getKey(this, "raiseNeededNotification");
      return jtx.getTransaction().getKVTransaction().watchKey(key);
    }

  // Internal salary monitoring logic

    // Invoked on my or any report's salary change
    @OnChange({ "salary", "reports.element.salary" })
    private void onReportSalaryChange() {
      if (this.isRaiseNeeded())
        this.getRaiseNeededNotification().increment();
    }

    // Compare my salary vs. my direct reports' average salary
    @OnValidate
    private boolean isRaiseNeeded() {
      int avgReportSalary = this.getReports()
        .stream()
        .mapToInt(Employee::getSalary)
        .average()
        .orElse(0);
      return this.getSalary() > avgReportSalary;
    }
}
```

## User Interfaces

User interfaces are normally built using the model-view-controller (MVC) pattern. In a typical pattern, a read-only model is constructed by querying the database for the latest relevant information. By "relevant" we mean the information that is to be displayed. The view builds the actual display based on this model. The controller consists of various buttons and widgets that allow the user to control what is supposed to be viewed.

The view may therefore need to change based on a change in viewing parameters (e.g., the controller's "next page" button pressed), or because the information shown has changed in the database and therefore the view has become out-of-date. Either case may be handled simply by rebuilding the model from a new query, then updating the view; this is a "refresh" operation. Often the user interface has a "Refresh" button for doing this.

Automating this update is easy when the update originates from a button or other controller entity, however, automating updates based on changes in the underlying database is harder, because this requires some sort of agent who listens for changes and then notifies the user interface to perform the refresh. The simpler forms of such a listening agent are often too inefficient: for example, it is usually not practical to update the user interface after any database change. Ideally, this listener only triggers when the part of the database on which the model is based changes.

When such an agent exists, it may also be possible for the notification to include information about exactly what changes occurred, so that the model does not have to be entirely reconstructed but instead can be "patched" by applying these changes. However, this optimization is rarely worth the complexity, because a human can only view so much information at a time, and therefore either reconstructing the model should be a fast operation or else you have a larger design problem to fix.

#### Loading View Data

If your key/value store supports `KVTransaction.mutableSnapshot()`, then the model is (re)created simply by taking a snapshot, a constant time operation. Be sure to `close()` the snapshot when you're done.

If the key/value store does not support `KVTransaction.mutableSnapshot()`, then perform a query and `copyOut()` the objects you need into an in-memory transaction; the copied objects then serve as the model.

#### Triggering View Refreshes

If your key/value store supports `KVTransaction.watchKey()`, efficient automated notification of database changes are possible using `Counter`s and key watches as described above:

  * For each view (or class of views), create a database object containing a `Counter` to be incremented any time the view needs to be refreshed
  * Add `@OnCreate`, `@OnDelete`, and/or `@OnChange` method(s) as needed to monitor for the relevant changes in the database
  * Within the annotated method(s), increment the `Counter`

At this point we have a `Counter` that increments every time the view needs to refresh. Now we finish up as follows:

  * Have each view monitor a `Future` returned by `KVTransaction.watchKey()`, where the key to watch corresponds to the `Counter` field (use `JTransaction.getKey()` to determine which key to watch)
  * When the `Future` triggers, refresh the model and view, get a new `Future`, and repeat

If you're using `RaftKVDatabase`, it is safe to load the model in a read-only transaction with `EVENTUAL_COMMITTED` consistency, which means no network traffic will be required.

Now you don't need a "Refresh" button :)

#### Query Paging

The `NavigableSetPager` utility class is useful for paging through a `NavigableSet` of query results.

In particular, use it when implementing a paging table view with *Previous* and *Next* buttons.
