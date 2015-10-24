## Getting Help

```
java -jar onebusaway.war -help
```

```
java -jar onebusaway.war -build -help
```

```
java -jar onebusaway.war -webapp -help
```

### Build Help

```
Usage:
  [args] gtfs_path [gtfs_path ...] output_directory
  [args] beans.xml output_directory

  Build a transit data bundle from GTFS feeds and other inputs.  The GTFS feeds can either be specified directly on the
  command line or in a Spring beans.xml file (or combinations of both).  The transit data bundle is written to the
  specified output directory.

Arguments:

  -skipTo=name    Skip to the specified bundle building phase.
  -only=name      Only execute the specified bundle building phase.  Can be repeated.
  -skip=name      Skip the specified bundle building phase.  Can be repeated.
  -include=name   Activate the specified bundle building phase if it is disabled by default.  Can be repeated.

  -onlyIfDoesNotExist                  Only run the bundle building process if the bundle output directory does not
                                       already exist.
  -additionalResourcesDirectory=path   Any files in the specified directory will be copied into the transit data bundle
                                       output directory.

  -bundleKey=value     Specify a key that
  -randomizeCacheDir   Use a random directory name for the bundle cache.  Useful when multiple instances of the bundle
                       builder are being run in parallel against the same bundle directory.

  -useDatabaseForGtfs               Load GTFS into a database as opposed to in-memory.
  -dataSourceDriverClassName=value  Use the specified driver class-name for a GTFS database JDBC data-source.
  -dataSourceUrl=value              Use the specified url for a GTFS database JDBC data-source.
  -dataSourceUsername=value         Use the specified username for a GTFS database JDBC data-source.
  -dataSourcePassword=value         Use the specified password for a GTFS database JDBC data-source.

  -osm=path    Load OpenStreetMap data from the specified file instead of using the OSM API.

For more documentation, see:

    http://developer.onebusaway.org/modules/onebusaway-application-modules/1.1.13/guides/transit-data-bundle-guide.html
```

### Webapp Help

```
Usage:
  (no args)                            Run a GUI-based wizard to configure transit data bundle and run your webapp

  -build [opts] gtfs.zip bundle        Build a transit data bundle, necessary to power the webapp
  -webapp [opts] bundle                Start the webapp, powered by the transit data bundle
  -help                                Show this message.

Running OneBusAway consists of two steps:

 1) Building a transit data bundle, combining raw transit data into optimized data structures for serving.
 2) Running the webapp, hosting the transit data stored in the bundle.

By default, if you run the quickstart with no arguments, it starts a GUI wizard that walks you through these two steps
with only the most basic configuration.

You can also run these steps from the command-line.  In the simplest case, you need a GTFS file, and a directory to
store your transit data bundle:

 % java -Xmx1G -server -jar onebusaway-quickstart.war -build path/to/your/gtfs.zip path/to/your/bundle
 % java -Xmx1G -server -jar onebusaway-quickstart.war -webapp path/to/your/bundle

Each phase (-build, -webappp) has specific options as well.  You can see all the options with the following commands:

 % java -jar onebusaway-quickstart.war -build -help
 % java -jar onebusaway-quickstart.war -webapp -help

If you aren't comfortable with the command-line, you can also run a GUI-based wizard to walk you through the various
configuration steps and get you up and running.

 % java -jar onebusaway-quickstart.war -gui

For more details, check out the full documentation on-line at:

  http://developer.onebusaway.org/modules/onebusaway-quickstart/${project.version}/index.html
```