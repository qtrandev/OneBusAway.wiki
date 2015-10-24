# Setting up OneBusAway for Miami-Dade Transit

### Outline of steps

1) Setting up the server environment. For example, use the Windows Server image on Amazon Web Service.  
2) Downloading and the OneBusAway files.  
3) Downloading the Miami-Dade Transit GTFS file.  
4) Creating a bundle for OneBusAway.  
5) Running the OneBusAway server with the bundle.  
6) Setting up a GTFS-Realtime (GTFS-RT) feed.  
7) Running the OneBusAway server with the GTFS-RT feed.  
8) Connecting to the server using mobile apps. For example, the Android app.  

#### 1. Setting up the server

1) Create a new Amazon Web Services Windows instance.  
2) Download and install Java 7.  
3) Configure the AWS instance security rules to allow port 8080 to be opened. The following can be used for testing only:  
![AWS security rule for testing](https://github.com/qtrandev/OneBusAway/blob/master/images/aws-security-rule-for-testing.png)

#### 2. Downloading OneBusAway files

1) Begin with the OneBusAway Quick Start Guide - http://developer.onebusaway.org/modules/onebusaway-application-modules/current/guides/quickstart-guide.html  
2) Download the onebusaway-quickstart-assembly-webapp.war file (rename to onebusaway.war for convenience).  
3) Place the file in its own folder such as c:\oba.  

#### 3. Downloading Miami-Dade Transit GTFS file

1) The GTFS file is a zip file containing all schedules, stops, and routes of the transit system. Download at http://www.miamidade.gov/transit/googletransit/current/google_transit.zip  
2) Other agencies can be obtained at http://www.gtfs-data-exchange.com or https://code.google.com/p/googletransitdatafeed/wiki/PublicFeeds  
3) Place the file in the same folder as onebusaway.jar such as c:\oba.  

#### 4. Creating a bundle for OneBusAway

1) Generate the bundle directory using the following command:
```
java -Xmx1G -server -jar onebusaway.war -build google_transit.zip mdtbundle
```
This will create a mdtbundle directory that is about 73MB.  
2) If you do not have files that big (files with only a few KB), there might have been an error due to how some agencies don't align stops and route shapes correctly. You may need to use the following command: 
```
java -server -Xmx1G -jar onebusaway.war -build -P tripEntriesFactory.throwExceptionOnInvalidStopToShapeMappingException=false -P distanceAlongShapeLibrary.localMinimumThreshold=50 -P distanceAlongShapeLibrary.maxDistanceFromStopToShapePoint=1000 google_transit.zip mdtbundle2
```
The second command above was needed for Miami-Dade Transit's zip file. The generated directory should be about 73MB.

#### 5. Running the OneBusAway server with the bundle

1) Run the OneBusAway server using the following command: 
```
java -Xmx1G -server -jar onebusaway.war -webapp mdtbundle
```
2) It should be running on port 8080. End any other application using port 8080 such as Apache. Access using a browser at localhost:8080 or directly at the public AWS address such as http://52.11.122.22:8080.  
3) Go to the map view. Zoom in to street level to see the buses. Also, the agency listed should be Miami Dade Transit.  
![Webapp map](https://github.com/qtrandev/OneBusAway/blob/master/images/webapp-map.png)

#### 6. Setting up a GTFS-Realtime (GTFS-RT) feed

1) More information on GTFS-RT can be found at https://developers.google.com/transit/gtfs-realtime  
2) Use an external server to host the GTFS-RT feeds.  
For example, a Trip Updates feed at https://miami-transit-api-nitrous.herokuapp.com/bus.json is:
```
{
  "header": {
    "gtfs_realtime_version": "1.0"
  },
  "entity": [
    {
      "id": "1786_12301",
      "trip_update": {
        "trip": {
          "trip_id": "3500454",
          "route_id": "123"
        },
        "stop_time_update": {
          "stop_sequence": 3,
          "departure": {
            "delay": 300
          }
        }
      }
    },
    {
      "id": "1036_06169",
      "trip_update": {
        "trip": {
          "trip_id": "3528023",
          "route_id": "150"
        },
        "stop_time_update": {
          "stop_sequence": 3,
          "departure": {
            "delay": 300
          }
        }
      }
    }
  ]
}
```
An example Vehicle Locations feed at http://miami-transit-api-gtfsrt.herokuapp.com/bus.json is:   
```
{
  "header": {
    "gtfs_realtime_version": "1.0"
  },
  "entity": [
    {
      "id": "1131_06342",
      "vehicle": {
        "trip": {
          "trip_id": "3500452",
          "route_id": "123"
        },
        "position": {
          "latitude": 25.79459,
          "longitude": -80.14376
        }
      }
    },
    {
      "id": "1786_12301",
      "vehicle": {
        "trip": {
          "trip_id": "3500454",
          "route_id": "123"
        },
        "position": {
          "latitude": 25.78047,
          "longitude": -80.14098
        }
      }
    }
  ]
}
```
Note that the feed should contain a file in the GTFS-RT format, so usually http://miami-transit-api-gtfsrt.herokuapp.com/bus.gtfsrt

#### 7. Running the OneBusAway server with the GTFS-RT feed

1) On Windows, OneBusAway has an GUI for running it. Run the following command to open the GUI:  
```
java -jar onebusaway.jar
``` 
![OneBusAway GUI](https://github.com/qtrandev/OneBusAway/blob/master/images/onebusaway-gui.png)  

2) Specify the directory of the bundle.  
![OneBusAway bundle directory](https://github.com/qtrandev/OneBusAway/blob/master/images/onebusaway-bundle.png)  

3) Choose to "Run webapp only".  

4) Specify the feeds to be used.  
![OneBusAway feeds](https://github.com/qtrandev/OneBusAway/blob/master/images/onebusaway-feeds.png)  

5) Finally, choose to run the OneBusAway instance. You should see the following output:  
![OneBusAway running output](https://github.com/qtrandev/OneBusAway/blob/master/images/onebusaway-running.png)  

#### 8. Connecting to the server using mobile apps

1) OneBusAway has mobile apps for various platforms that can be used once the server is online.  

2) Using the webapp, create an admin account (the 1st account created is admin/password). Add the following API keys to the configuration:  
Android: v1_BktoDJ2gJlu6nLM6LsT9H8IUbWc=cGF1bGN3YXR0c0BnbWFpbC5jb20=  
iPhone: org.onebusaway.iphone  
Windows Phone: v1_C5+aiesgg8DxpmG1yS2F/pj2zHk=c3BoZW5yeUBnbWFpbC5jb20==  
Windows 8: 693c0a55-9ef0-4302-8bc3-f9b2db93e124  

3) For Android the OneBusAway server can be configured in the Preferences:  
![OneBusAway Android app server configuration](https://github.com/qtrandev/OneBusAway/blob/master/images/android-custom-server.png)  

4) With a working Trip Updates feed, the delay can be seen in the Android app. In this example, stop sequence 3 of route 123 has a delay of 5 minutes.  
![OneBusAway Android app trip updates delay](https://github.com/qtrandev/OneBusAway/blob/master/images/android-gtfs-realtime.png)  

# Resources

* Tampa Bay(HART)'s OneBusAway server - http://api.tampa.onebusaway.org
* Links to online GTFS-RT feeds - https://github.com/harrytruong/gtfs_realtime_json
* Example feeds: http://rtu.york.ca/gtfsrealtime/VehiclePositions and http://developer.mbta.com/lib/GTRTFS/Alerts/VehiclePositions.pb  
* ProtoBuf Parser to convert gtfsrt files to text - http://realtime.mbta.com/Portal/Content/Download/GTFS-realtime_Parser.zip