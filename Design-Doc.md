# Project Definition and Requirements

## Overview
This project is to develop a LabVIEW desktop application for a biomechanics test rig. The application will read measurement data from an Arduino over a serial connection, display the data live during a test, and save it to file for later analysis.

The final software will capture:
- 1 pressure channel
- 3 temperature channels

The software will:
- convert the temperature readings into °C
- calculate mean values for each channel
- provide a simple interface suitable for use on a lab PC by an end user rather than another developer

## Business Need
The software is needed to support a biomechanics research test setup where pressure and temperature data must be captured reliably, viewed live during a run, and saved in a format that can be analysed afterwards.

The deliverable is a dedicated LabVIEW application that supports:
- live monitoring
- data logging
- basic run summary information for the researcher

## Scope

### In Scope
- Connect to an Arduino over serial and receive measurement data
- Acquire and display **1 pressure channel** and **3 temperature channels**
- Show live numeric values during acquisition
- Show live trend graphs during acquisition
- Allow the user to start and stop recording from the UI
- Save logged data to a timestamped CSV file with clear column headings
- Convert raw temperature readings into °C using a documented conversion method
- Calculate mean values for each channel over the run
- Handle malformed or out-of-range values safely and show a clear warning
- Build and deploy the final solution as a LabVIEW application / installer for use on lab machines

### Out of Scope
- Designing or modifying the Arduino hardware
- Sensor hardware calibration work
- Database or cloud integration
- Remote monitoring
- Any personal or sensitive data handling
- Multi-user permissions or login systems

## KPIs / Success Criteria
The project will be considered successful if:

- The application can connect to the correct serial port and begin receiving valid data
- Live pressure and temperature values are shown clearly during a run
- Live trend graphs update correctly while acquisition is running
- The software correctly handles **1 pressure** and **3 temperature** channels
- Data is saved to a timestamped CSV file with sensible headings and readable structure
- Temperature readings are converted and shown in °C
- Mean values are calculated for each channel over the run
- The application stays responsive during longer runs and does not freeze during normal use
- Bad serial data or out-of-range values are handled safely and visibly
- The final build can be deployed and run successfully on the target lab machine
- A non-developer user can carry out a basic run without needing to edit code

## Stakeholders and Roles
- **Researcher / end user** - Provides the practical requirement and confirms whether the delivered software is suitable for the test setup
- **Software Developer** - Responsible for requirements capture, software design, LabVIEW development, testing, debugging, documentation, and deployment
- **Specialist Technician / hardware contributor** - Responsible for the Arduino-side setup and serial data output used by the LabVIEW software
- **Manager / approver** - Provides oversight, support, and workplace approval for the project

## Data Interface and Processing Responsibilities
The serial data format and the split of responsibilities between Arduino and LabVIEW were agreed during early planning.

### Arduino Responsibilities
The Arduino will:
- acquire the sensor readings
- output **1 pressure value**
- output **3 raw 10-bit temperature readings**
- send the values to the PC over the agreed serial interface

### LabVIEW Responsibilities
The LabVIEW application will:
- read and parse the incoming serial data
- convert each raw temperature reading into a voltage
- convert the voltage into temperature in °C
- display the converted temperature values live
- log the converted temperature values to file
- calculate mean values for each channel

### Pressure Handling
The pressure value does not require additional conversion in LabVIEW and will be displayed and logged using the value received from the Arduino.

> Note: temperature values are provided to LabVIEW as raw 10-bit ADC readings. The exact conversion method from raw reading to voltage and then to °C will be defined in the software design and implemented in LabVIEW.

## Functional Requirements
- **FR1** - The software shall allow the user to select a serial port and connect to / disconnect from the Arduino
- **FR2** - The software shall acquire one pressure channel from the incoming serial data
- **FR3** - The software shall acquire three temperature channels from the incoming serial data
- **FR4** - The software shall display live values for all channels during acquisition
- **FR5** - The software shall display live trend graphs during acquisition
- **FR6** - The software shall allow the user to start and stop recording
- **FR7** - The software shall save recorded data to a timestamped CSV file with clear headings
- **FR8** - The software shall convert raw temperature readings into °C before display and logging
- **FR9** - The software shall calculate mean values for each channel over the run
- **FR10** - The software shall detect malformed serial data and handle it without crashing
- **FR11** - The software shall detect out-of-range values and show a visible warning to the user
- **FR12** - The finished solution shall be built as a LabVIEW application suitable for deployment to a lab PC

## Non-Functional Requirements
- **NFR1 - Reliability:** The software should remain stable and responsive during extended runs
- **NFR2 - Maintainability:** The code should be structured in a logical, modular way so that acquisition, parsing, display, and logging can be updated without major rework
- **NFR3 - Usability:** The UI should be simple enough for a researcher or technician to use without needing to understand the block diagram
- **NFR4 - Data Integrity:** Saved files should be consistent, readable, and clearly structured
- **NFR5 - Security / Compliance:** The software and output files must not store personal or sensitive data
- **NFR6 - Deployment:** The final executable should run on the intended lab machine with the required runtime components
- **NFR7 - Error Handling:** Failures should be obvious and controlled rather than silent
- **NFR8 - Performance:** The software should process incoming data fast enough for live display and logging during normal operation

## Assumptions and Dependencies
- The Arduino will output data in a consistent agreed serial format
- The required LabVIEW runtime / installer support will be available on the target machine
- Sensor conversion information and calibration values will be available
- The system will only handle sensor data and not personal data
- The hardware setup will be available for integration and testing


## Constraints, Risks, and Compliance

### Constraints
- The software depends on the Arduino providing data in the agreed serial format.
- The software depends on access to the target lab machine and the required LabVIEW runtime support.
- The project depends on the hardware being available for integration and testing.

### Key Risks
- Changes to the serial message structure may require parser updates.
- Long acquisition runs may expose reliability or shutdown issues.
- Malformed serial data may cause incorrect parsing if validation is not handled correctly.
- Deployment may fail if the target machine is missing required runtime components.

### Compliance and Good Practice
- The application will not capture or store personal or sensitive data.
- Logged files will contain experimental sensor data only.
- Project files and code will be stored and version controlled using the agreed team workflow.
- The final application will be deployed in a controlled way using a built executable / installer rather than ad hoc file copying.

## Project Plan
The work will be completed in short stages rather than as one fixed waterfall-style pass through the lifecycle.

1. **Requirements and planning**  
   Confirm stakeholder needs, define scope, agree current requirements, and document the serial interface at a high level.

2. **Design**  
   Produce the UI layout, software architecture, and data handling approach.

3. **Implementation**  
   Build the serial connection, parsing, live display, temperature conversion, logging, and mean value calculation.

4. **Testing and debugging**  
   Test normal behaviour, boundary cases, and fault cases, then fix any issues found.

5. **Deployment and handover**  
   Build the executable / installer, test it on the target environment, and produce brief user guidance.

## Methodology Rationale
An iterative / agile approach makes more sense for this project than a strict waterfall approach.

The initial request changed during early clarification, with the temperature channel requirement increasing from 2 to 3. That showed the detail was still developing, so it made more sense to work in short cycles where the design and implementation could be adjusted without causing unnecessary rework.

A fully rigid waterfall approach would have been less suitable because it assumes the requirements are stable up front. In this case, the project was small enough to stay controlled, but flexible enough to benefit from iteration. That fits well with the planned modular LabVIEW design and with the need to refine data handling, UI layout, and fault handling as the project developed.


# Design and Architecture

## Overview
This page describes the software design for the biomechanics data acquisition application. The design aims to produce a LabVIEW application that is responsive during live acquisition, easy to maintain, and suitable for deployment on a lab PC.

The software will:
- receive serial data from an Arduino
- parse one pressure value and three temperature values
- convert the temperature values into °C
- display live data to the user
- log data to CSV
- calculate mean values for each channel
- handle bad data safely

## Design Goals
The main design goals are:

- **Responsiveness** - the user interface should remain usable during acquisition and logging
- **Maintainability** - parsing, conversion, display, and logging should be separated so that changes can be made without major rework
- **Reliability** - the software should run for extended periods without freezing or corrupting data
- **Usability** - the UI should be simple enough for a researcher or technician to use without needing to understand the code
- **Safe handling of bad data** - malformed serial data or invalid sensor values should not crash the application or silently produce misleading results

## Design Approach
The application will use an **event-driven producer-consumer architecture**.

This approach was chosen because it separates user interaction, acquisition, and file writing into distinct parts of the program. That makes the application more responsive and easier to maintain than a single-loop design where UI handling, serial reading, processing, and file I/O all compete in the same loop.

### Why This Approach Was Chosen
Compared with a simpler procedural single-loop design, the chosen approach provides:

- better UI responsiveness during logging
- clearer separation of responsibilities
- easier debugging and testing
- lower risk of the UI freezing because of file operations
- a more maintainable structure for future updates

## High-Level Architecture

```mermaid
flowchart LR
    A[User Interface / Event Handling] --> B[Acquisition Control]
    B --> C[Serial Read]
    C --> D[Parse Incoming Data]
    D --> E[Validate Field Count and Format]
    E --> F[Pressure Pass-Through]
    E --> G[Temperature Conversion]
    F --> H[Update UI]
    G --> H[Update UI]
    F --> I[Build Log Record]
    G --> I[Build Log Record]
    I --> J[Logging Loop / CSV Write]
    H --> K[Run Summary / Mean Calculation]
