Permazen is availble from [Maven Central](http://search.maven.org/#search|ga|1|g%3Aio.permazen):

```xml
    <dependency>
        <groupId>io.permazen</groupId>
        <artifactId>permazen</artifactId>
    </dependency>
```

You should also add the key/value store module(s) for whatever key/value store(s) you want to use, e.g.:

```xml
    <dependency>
        <groupId>io.permazen</groupId>
        <artifactId>permazen-kv-array</artifactId>
    </dependency>
```

or from the [Ivy RoundUp](https://github.com/archiecobbs/ivyroundup/) ivy repository:

```xml
<dependency org="io.permazen" name="permazen"/>
```

There is a [demo distribution ZIP file](http://search.maven.org/#search|ga|1|a%3Apermazen-demo) that lets you play with the Permazen command line and GUI, using a simple database of the solar system.

Changes are noted [here](https://github.com/permazen/permazen/blob/master/CHANGES.txt).
