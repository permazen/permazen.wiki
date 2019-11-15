Here's an example of a class that allows you to connect to your application using `telnet` and examine the database, etc.

This example assumes you have a Spring application and want to predefine a `$context` variable that refers to the Spring application context. This makes it easy to access all your Spring beans from the console.

For this you'll need to include Maven module `permazen-cli-telnet`.

```java
import io.permazen.Permazen;
import io.permazen.cli.CliSession;
import io.permazen.cli.telnet.TelnetConsole;
import io.permazen.parse.expr.ConstValue;

import java.io.File;
import java.io.IOException;
import java.net.Socket;

import org.dellroad.stuff.net.SocketAcceptor;
import org.dellroad.stuff.net.SocketHandler;
import org.springframework.context.ApplicationContext;
import org.springframework.context.ApplicationContextAware;

/**
 * Listens for incoming telnet connections and connect them to the Permazen CLI console.
 */
public class ConsoleListener extends SocketAcceptor implements SocketHandler, ApplicationContextAware {

    private Permazen jdb;
    private boolean allowNewSchema;
    private String description;
    private File historyFile;

    private ApplicationContext applicationContext;

    public void setPermazen(final Permazen jdb) {
        this.jdb = jdb;
    }

    public void setAllowNewSchema(final boolean allowNewSchema) {
        this.allowNewSchema = allowNewSchema;
    }

    public void setDescription(final String description) {
        this.description = description;
    }

    public void setHistoryFile(final File historyFile) {
        this.historyFile = historyFile;
    }

// Lifecycle

    @Override
    public void start() {
        if (this.jdb == null)
            throw new IllegalArgumentException("no jdb configured");
        super.start();
    }

// ApplicationContextAware

    @Override
    public void setApplicationContext(final ApplicationContext applicationContext) {
        this.applicationContext = applicationContext;
    }

// SocketAcceptor

    @Override
    protected SocketHandler getSocketHandler(Socket socket) throws IOException {
        return this;
    }

// SocketHandler

    @Override
    public void handleConnection(Socket socket) throws IOException {

        // Run console
        final String socketDesc = socket.getInetAddress().getHostAddress() + ":" + socket.getPort();
        this.log.info("CLI console connection from " + socketDesc + " started");
        try {

            // Setup CLI session
            final TelnetConsole console = TelnetConsole.create(this.jdb, socket);
            final CliSession session = console.getSession();
            session.setAllowNewSchema(this.allowNewSchema);
            session.setDatabaseDescription(this.description);

            // Load standard functions and commands, as well as our custom ones
            session.loadFunctionsFromClasspath();
            session.loadCommandsFromClasspath();

            // Pre-configure some common imports for convenience
            session.getImports().add("java.io.*");
            session.getImports().add("java.net.*");
            session.getImports().add("java.util.*");
            session.getImports().add("java.util.stream.*");
            session.getImports().add("io.permazen.*");
            session.getImports().add("io.permazen.core.*");
            session.getImports().add("io.permazen.util.*");
            // session.getImports().add("com.example.mydatamodel.*");  - add your application model classes

            // Pre-set some special variables
            session.getVars().put("context", new ConstValue(this.applicationContext));
            session.getVars().put("console", new ConstValue(console));
            session.getVars().put("session", new ConstValue(session));

            // Configure a history file for command history
            if (this.historyFile != null)
                session.getConsole().setHistoryFile(this.historyFile);

            // Run the console
            console.run();
        } finally {
            this.log.info("CLI console connection from " + socketDesc + " disconnected");
        }
    }

    @Override
    public void stop(Thread thread, Socket socket) {
    }
}
```