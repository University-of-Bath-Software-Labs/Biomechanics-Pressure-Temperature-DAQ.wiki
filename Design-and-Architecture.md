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

## Wireframe
<img alt="Wireframe image" src="https://github.com/user-attachments/assets/17e6f6d4-35e9-4bf5-a0b7-137a7b0480cd" />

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
