# Setting up OneBusAway for multiple agencies

### Outline of steps

1) Set up the OneBusAway environment with onebusaway.war and the the GTFS files.  
2) Create the bundle.xml file.  
3) Generate the combined bundle file.  
4) Run the onebusaway.jar web app.
5) Add the mobile app API keys.

#### 1. Setting up the OneBusAway environment

1) Follow the instructions at [Home](../Home) through step "3. Downloading Miami-Dade Transit GTFS file".  
2) Download any other GTFS zip file such as miami.zip and broward.zip.  
3) Go to http://developer.onebusaway.org/modules/onebusaway-application-modules/1.1.11/guides/transit-data-bundle-guide.html for a reference of the instructions.  

#### 2. Create the bundle.xml file

1) Create a bundle.xml file in the same directory as onebusaway.war with the following contents:  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">

    <bean id="gtfs-bundles" class="org.onebusaway.transit_data_federation.bundle.model.GtfsBundles">
        <property name="bundles">
            <list>
                <ref bean="gtfsA" />
                <ref bean="gtfsB" />
                <!-- References to other GTFS feeds could go here -->
            </list>
        </property>
    </bean>

    <bean id="gtfsA" class="org.onebusaway.transit_data_federation.bundle.model.GtfsBundle">
        <property name="path" value="miami.zip" />
        <property name="defaultAgencyId" value="1" />
        <property name="agencyIdMappings">
            <map>
                <!-- Map GTFS Agency IDs to their APTA Agency Id -->
                <entry key="MDT" value="1" />
            </map>
        </property>
    </bean>

    <bean id="gtfsB" class="org.onebusaway.transit_data_federation.bundle.model.GtfsBundle">
        <property name="path" value="broward.zip" />
        <property name="defaultAgencyId" value="2" />
        <property name="agencyIdMappings">
            <map>
                <!-- Map GTFS Agency IDs to their APTA Agency Id -->
                <entry key="BCT" value="2" />
            </map>
        </property>
    </bean>
 
</beans>
```
For each agency's GTFS zip file, create a <bean></bean> section. Note the file "miami.zip" is specified.    
```xml
    <bean id="gtfsA" class="org.onebusaway.transit_data_federation.bundle.model.GtfsBundle">
        <property name="path" value="miami.zip" />
        <property name="defaultAgencyId" value="1" />
        <property name="agencyIdMappings">
            <map>
                <!-- Map GTFS Agency IDs to their APTA Agency Id -->
                <entry key="MDT" value="1" />
            </map>
        </property>
    </bean>
```
Remember to reference each bean in the <list></list> section
```xml
                <ref bean="gtfsA" />
                <ref bean="gtfsB" />
```

#### 3. Generate the combined bundle file

1) Use the following command to generate the bundle directory:  
```
java -server -Xmx1G -jar onebusaway.war -build -P tripEntriesFactory.throwExceptionOnInvalidStopToShapeMappingException=false -P distanceAlongShapeLibrary.localMinimumThreshold=50 -P distanceAlongShapeLibrary.maxDistanceFromStopToShapePoint=1000 bundle.xml combinedbundle
```
2) After the bundle is generated, go to the 'combinedbundle' directory and check that it is about 111MB.  

#### 4. Run the onebusaway.jar web app

1) Run the following command:  
```
java -Xmx1G -server -jar onebusaway.war
```
2) Note that the -server option allows more memory to be allocated.  
3) Specify the bundle directory when prompted. Ex: "C:\oba\combinedbundle"

### 5. Add the mobile app API keys

1) 