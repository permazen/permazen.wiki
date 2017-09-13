## Migrating Code to Permazen

JSimpleDB has been renamed to **Permazen**. This affects Java code packaging, etc.

To migrate from JSimpleDB to Permazen:

* Change all Java package names `org.jsimpledb...` to `io.permazen...`
* Change these Java class names:
  * Change annotations `@JSimpleClass` to `@PermazenType`
* If you're using `jsimpledb-spring`:
  * Change XML namespace `http://jsimpledb.googlecode.com/schema/jsimpledb` to `http://permazen.io/schema/spring/permazen`
  * The XSD can be found at `http://permazen.github.io/permazen-spring/permazen-spring/src/main/resources/io/permazen/spring/permazen-1.0.xsd`
  * Change `<jsimpledb:foo>` XML tags to `<permazen:foo>`
* If you're using `jsimpledb-ant`:
  * Change `urn:io.permagen.ant` to `urn:io.permagen.ant`
  * Update `<taskdef>` tags to update package name `org.jsimpledb.ant` to `io.permazen.ant`
