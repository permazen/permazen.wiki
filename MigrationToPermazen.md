## Migrating Code to Permazen

JSimpleDB has been renamed to **Permazen**. This affects Java code packaging, etc.

To migrate from JSimpleDB to Permazen:

* Change all Java package names `io.permazen...` to `io.permazen...`
* Change these Java class names:
  * In `jsimpledb-main`:
    * `@JSimpleClass` to `@PermazenType`
    * `JSimpleDB` to `Permazen`
    * `JSimpleDBFactory` to `PermazenFactory`
    * `JSimpleDBException` to `PermazenException`
    * Change method `JSimpleDBFactory.newJSimpleDB()` to `PermazenFactory.newPermazen()`
    * Change enum constant `SessionMode.JSIMPLEDB` to `SessionMode.PERMAZEN`
  * In `jsimpledb-spring`:
    * `JSimpleDBBeanDefinitionParser` to `PermazenBeanDefinitionParser`
    * `JSimpleDBClassScanner` to `PermazenClassScanner`
    * `JSimpleDBExceptionTranslator` to `PermazenExceptionTranslator`
    * `JSimpleDBFactoryBean` to `PermazenFactoryBean`
    * `JSimpleDBFieldTypeScanner` to `PermazenFieldTypeScanner`
    * `JSimpleDBNamespaceHandler` to `PermazenNamespaceHandler`
    * `JSimpleDBTransactionManager` to `PermazenTransactionManager`
* If you're using `jsimpledb-spring`:
  * Change XML namespace `http://jsimpledb.googlecode.com/schema/jsimpledb` to `http://permazen.io/schema/spring/permazen`
  * The new XSD location is `http://permazen.github.io/permazen/permazen-spring/src/main/resources/io/permazen/spring/permazen-1.0.xsd`
  * Change `<jsimpledb:foo>` XML tags to `<permazen:foo>`
  * MessageConverter payload MIME types have changed:
    * `application/x-jsimpledb-kvstore` to `application/x-permazen-kvstore`
    * `application/x-jsimpledb-transaction` to `application/x-permazen-transaction`
* If you're using `jsimpledb-ant`:
  * Change `urn:io.permagen.ant` to `urn:io.permagen.ant`
  * Update `<taskdef>` tags to update package name `io.permazen.ant` to `io.permazen.ant`
* If you're using `jsimpledb-kv-spanner`:
  * Default Spanner database name changed from `jsimpledb` to `permazen`
* If you're using `jsimpledb-kv-bdb`:
  * Default Berkeley DB database name changed from `JSimpleDB` to `Permazen`
* If you're using `jsimpledb-maven-plugin`:
  * Default schema file locations have changed; see plugin docs
* Miscellaneous other changes you are unlikely to need but listed here for completeness:
  * Change JAR file directory `META-INF/jsimpledb/` to `META-INF/permazen/`
  * Bean names in `jsimpledb-guiapp` have changed from `jsimpledb*` to `permazen*`
