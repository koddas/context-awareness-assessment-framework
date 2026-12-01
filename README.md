# Contextual Awareness Assessment Model

This four-level model is used to assess context awareness in travel support applications. Context awareness is assessed for each of the ten aspects described below. An application is considered to have attained a particular level of contextual awareness for an aspect if it: 

0. s unaware of any contextual data within the aspect.

1. Has access to contextual data within an aspect but does not use it to alter information or functionality on its own initiative. Contextual data may still be used in user-driven activities, such as journey searches

2. Autonomically adjusts information according to at least one contextual data type within the aspect.

3. Autonomically adjusts functionality according to at least one contextual data type within the aspect.

[The assessment form](Context%20Awareness%20Assessment%20Framework.pdf) is available for download from here.

## Holmberg's Traveller's Context Model

This assessment model is based on Holmberg’s contextual model for PT travel support applications, consisting of ten contextual aspects.

<img src="tcm.png" title="Holmberg's Traveller's Context Model" alt="Holmberg's Traveller's Context Model" width="428">

### Ability-related context

Encompasses the user's cognitive capacity alongside their cognitive and physical abilities. Examples of data sources include:

- Application and operating system settings.

- (Dis)abilities stated during trip planning.

- Devices coupled with the phone.

### Environmental context

Describes what the world around the traveller is like. Examples of data points include light and noise levels, weather-related data such as precipitation, temperature, and wind, and ambient sound. Examples of data sources include:

- Weather services

- Phone-based sensors, such as microphones and light sensors

- Sensors in infrastructure, such as weather meters

### Habitual context

Encompasses the user's travel habits, encoded as patterns in historical travel data. Habits can also be deduced from saved and monitored trips. Examples of data sources include:

- Historical travel records and previously purchased tickets

- Explicitly stated interests and settings

- Calendar entries

- App usage logs

### Intentional  context

Describes the objective and intent of the current journey. This differs from the journey's destination, answering the question "why", rather than "where to". Examples of data sources include:

- Ticket details

- Calendar entries

- Explicitly stated intent from trip searches

### Situational context

Encompasses information on what goes on around the traveller, such as traffic congestion, disruptions, disturbances, emergencies, and sports events. Examples of data sources include:

- Disturbance and disruption information from traffic operators and authorities

- Emergency services notifications

- Local authorities' event calendars

### Social context

Concerns the identities and number of and relationships between the traveller and others, such as acquaintances, co-travellers, and PT staff. Examples of data sources include:

- Phone contacts

- Tickets purchased

- Proximity data

### Spatial context

Covers not only current location and position, but also origin, destination, direction, and movement. Examples of data sources include:

- Tickets purchased

- Journey search parameters

- GNSS-based positioning

- WiFi scanning

- Bluetooth beacon positioning

- Phone sensors, such as accelerometers

### Technical context

Rrelates to the capabilities and constraints of the device on which the application is executed. These cover, for example,  whether the application can access external peripherals such as headphones or smartwatches, other applications on the device, or sensors on the device, such as cameras or microphones. Identifying these aspects is usually handled via the operating system’s mechanisms for device detection and configuration settings.

### Temporal context

Includes date, time, time window (for example, a ticket's validity period), and duration. Examples of data sources include:

- Device clock

- Tickets purchased

- Journey search parameters

### Vehicular context

Relates to the vehicle with which the user is currently travelling. They include the status and identity of a given vehicle, as well as, for example, crowdedness and means of transport. Examples of data sources include:

- Tickets purchased

- Ticket validation

- Bluetooth or WiFi scanning

- [GTFS](https://gtfs.org/) feeds

- Camera- or microphone-based identification

## Assessing the assessment framework

During the development of the assessment framework, we assessed its understandability and the usefulness. For the understandability assessment, we let a number of researchers assess a [fictious travel support application](Description%20of%20a%20model%20travel%20support%20application.pdf). For the usefulness assessment, the researchers behind the framework performed an [assessment of 23 applications](List%20of%20surveyed%20TPAs.pdf).
