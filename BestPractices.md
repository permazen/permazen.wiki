
This documents some "best practices" when using JSimpleDB.

## Singletons

Often a singleton database instance is needed.

This is easy; here's an example:

```java
@JSimpleClass
public abstract class SystemSettings {

    /**
     * Get the singleton instance.
     */
    public static SystemSettings getInstance() {
        final NavigableSet<SystemSettings> set = JTransaction.getCurrent().getAll(SystemSettings.class);
        try {
            return set.iterator().next();
        } catch (NoSuchElementException e) {
            return JTransaction.getCurrent().create(SystemSettings.class);
        }
    }

    ...
}
```

## Transactions

JSimpleDB key/value stores are permitted to throw `RetryTransactionException`s in cases of conflicts, optimistic lock failure, etc. Therefore, code must be prepared to retry. The easiest way to do this is with the `@RetryTranasaction` annotation from dellroad-stuff, e.g.:

```java
@RetryTranasaction
@Transactional
public void doWhatever() {
    ...
}
```

In addition, for some key/value stores, a `RetryTransactionException` can mean that the transaction may have actually succeeded. Therefore, transactions must be written so as to be idempotent. Often this is already the case (e.g., creating a new user where the username must be unique), but in cases where it's not, the `java.util.UUID` class can be used make things idempotent:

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

## User Interfaces

User interfaces are normally built using the model-view-controller (MVC) pattern. In a typical pattern, a read-only model is constructed by querying the database for the latest relevant information. By "relevant" we mean the information that is to be displayed. The view builds the actual display based on this model. The controller consists of various buttons and widgets that allow the user to control what is supposed to be viewed.

The view may therefore need to change based on a change in viewing parameters (e.g., the controller's "next page" button pressed), or because the information shown has changed in the database and therefore the view has become out-of-date. Either case may be handled simply by rebuilding the model from a new query, then updating the view; this is a "refresh" operation. Often the user interface has a "Refresh" button for doing this.

Automating this update is easy when the update originates from a button or other controller entity, however, automating updates based on changes in the underlying database is harder, because this requires some sort of agent who listens for changes and then notifies the user interface to perform the refresh. The simpler forms of such a listening agent are often too inefficient: for example, it is usually not practical to update the user interface after any database change. Ideally, this listener only triggers when the part of the database on which the model is based changes.

When such an agent exists, it may also be possible for the notification to include information about exactly what changes occurred, so that the model does not have to be entirely reconstructed but instead can be "patched" by applying these changes. However, this optimization is rarely worth the complexity, because a human can only view so much information at a time, and therefore either reconstructing the model should be a fast operation or else you have a larger design problem to fix.

JSimpleDB supports user interfaces in a couple of ways.

If your key/value store supports `KVTransaction.mutableSnapshot()`, then the model is (re)created simply by taking a snapshot, a constant time operation. Be sure to `close()` the snapshot when you're done.

If the key/value store does not support `KVTransaction.mutableSnapshot()`, then perform a query and `copyOut()` the objects you need into an in-memory transaction; the copied objects then serve as the model.

If your key/value store supports `KVTransaction.watchKey()`, efficient automated notification of database changes are possible as follows:

  * For each view (or class of views), create a database object containing a `Counter` to be incremented any time the view needs to be refreshed
  * Add `@OnCreate`, `@OnDelete`, and/or `@OnChange` method(s) as needed to monitor for the relevant changes in the database
  * Within the method(s), increment the `Counter`

At this point we have a `Counter` that increments every time the view needs to refresh:

  * Have the view monitor the `Future` returned by `KVTransaction.watchKey()`, where the key to watch corresponds to the `Counter` field (use `JTransaction.getKey()` to determine which key to watch)
  * When the `Future` triggers, refresh the model and view, get a new `Future`, and repeat

Now you don't need a "Refresh" button :)
