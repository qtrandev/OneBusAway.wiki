# Setting up OneBusAway for multiple agencies

### Outline of steps

1) Set up the OneBusAway environment with onebusaway.war and the the GTFS files.  
2) Create the bundle.xml file.  
3) Generate the combined bundle file.  

#### 1. Setting up the OneBusAway environment

1) Follow the instructions at [Home](../Home) through step "3. Downloading Miami-Dade Transit GTFS file".  
2) Download any other GTFS zip file such as miami.zip and broward.zip.  
3) Go to http://developer.onebusaway.org/modules/onebusaway-application-modules/1.1.11/guides/transit-data-bundle-guide.html for a reference of the instructions.  

#### 2. Create the bundle.xml file

1) Create a bundle.xml file in the same directory as onebusaway.war with the following contents  
```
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

#### 3. Generate the combined bundle file

1) 
