Over time, carbon-c-relay grew a lot of options.  Here is a list of flags that control the behaviour of the relay.
* -v

    Shows version of the relay.  When a release, shows the (build) date, when built from git, shows the latest hash and dirty marker.
* -f

    File to read main configuration rules from.  Clusters, matches, aggregates, rewrites etc. go in this file.  Reading from stdin is not supported.
* -p

    Port to listen on for incoming connections for graphite line mode protocol  This usually is port 2003, but can be anything.  Based on your system, the relay will open up listeners on both IPv4 and IPv6 sockets, in TCP and UDP mode.  In addition, a unix socket in `/tmp/.s.carbon-c-relay.2003` is created, where `/tmp` can be overridden at compile time by defining TMPDIR and `2003` is replaced with the port number given as argument to this flag.
* -i

    Interface to restrict listening for incoming connections to.  This should be a hostname or IP address of the interface.  When not specified, the relay listens on all available interfaces, see `-p`.
* -l

    Log output to file, instead of writing to stdout and stderr.  To re-open this logfile while running, send `SIGHUP` to the process.
* -w

    Number of workers to use.  In the statistics metrics, called "dispatchers".  The dispatchers are the threads reading from incoming connections and performing the necessary (routing) steps on the metrics.  The idea is that more dispatchers can handle more connections at the same time.  In practice you might find you don't need that many to handle a large amount of connections.
* -b

    Batch size used when sending metrics to a server.