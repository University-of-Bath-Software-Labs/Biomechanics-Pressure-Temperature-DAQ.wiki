
# Testing and Validation

## Overview
This page defines the planned testing approach for the biomechanics pressure and temperature data acquisition application.

The purpose of testing is to confirm that the software:
- meets the agreed functional requirements
- handles invalid data safely
- remains usable during normal operation
- can be deployed and used on the target lab machine

The testing approach is intentionally lightweight because this is a small internal application, but it still includes unit testing, functional testing, user acceptance testing, and a non-functional stress test. This supports the project requirement to create test scenarios from the specification and to use testing results to identify and correct issues.

## Test Approach
The planned testing is split into four levels:

1. **Unit tests**  
   Used for isolated logic such as temperature conversion and parsing.  
   These tests will follow the **Arrange - Act - Assert** structure.

2. **Functional / system tests**  
   Used to confirm that the full application behaves correctly against the agreed requirements.

3. **User acceptance test (UAT)**  
   A simple manual check that the finished application is usable for the intended workflow on the lab setup.

4. **Non-functional stress test**  
   Used to check reliability during longer operation and during stop / shutdown behaviour under load. This is also the main opportunity to investigate any more complex reliability issue if one is found.

## Test Environment
Testing will be carried out using:
- the LabVIEW development environment
- the Arduino-based serial data source
- the target or equivalent lab PC
- generated or controlled serial input where needed for repeatable checks

## Unit Tests

### UT1 - Temperature Conversion from Raw ADC to °C
**Related requirements:** FR8, FR9  
**Purpose:** Confirm that the conversion logic correctly converts a raw 10-bit temperature reading into voltage and then into °C.  
**Method:** Arrange - Act - Assert

- **Arrange:** Provide known raw ADC input values and expected converted outputs based on the agreed conversion formula.
- **Act:** Run the conversion subVI / logic.
- **Assert:** Confirm the calculated voltage and temperature match the expected values within an acceptable tolerance.

**Expected result:** Known input values produce the correct converted temperature output.  

### UT2 - Serial Parsing of a Valid Record
**Related requirements:** FR2, FR3, FR10  
**Purpose:** Confirm that a correctly formatted serial line is parsed into one pressure value and three temperature values.  
**Method:** Arrange - Act - Assert

- **Arrange:** Provide a valid example serial line in the agreed format.
- **Act:** Run the parsing logic.
- **Assert:** Confirm that all expected fields are extracted correctly and assigned to the correct outputs.

**Expected result:** The parser returns the correct pressure value and three temperature values without error.  

## Functional / System Tests

### FT1 - Serial Connection and Live Display
**Related requirements:** FR1, FR4, FR5  
**Purpose:** Confirm that the software can connect to the Arduino and display live values and graphs.  

**Steps:**
1. Launch the application.
2. Select the correct COM port.
3. Connect to the Arduino.
4. Observe live pressure and temperature values.
5. Observe graph updates.

**Expected result:** The application connects successfully and displays live values and updating graphs.

### FT2 - CSV Logging and Mean Values
**Related requirements:** FR6, FR7, FR9  
**Purpose:** Confirm that the application records data to CSV and calculates mean values correctly.  

**Steps:**
1. Start acquisition.
2. Start recording.
3. Allow data to run for a short period.
4. Stop recording.
5. Open the generated CSV file.
6. Check that the file has correct headings and recorded rows.
7. Check that mean values are shown or calculated correctly.

**Expected result:** A timestamped CSV file is created with the correct structure, and mean values are produced correctly.

### FT3 - Malformed Serial Data Handling
**Related requirements:** FR10, FR11  
**Purpose:** Confirm that malformed or invalid serial input is handled safely.  

**Steps:**
1. Provide an invalid or incomplete serial line.
2. Observe software behaviour.
3. Repeat with non-numeric or missing-field input if possible.

**Expected result:** The software does not crash, invalid data is not treated as valid measurement data, and a visible warning or controlled error state is shown.

### FT4 - Deployment Check
**Related requirements:** FR12, NFR6  
**Purpose:** Confirm that the built application runs correctly on the target machine.  

**Steps:**
1. Deploy the built executable / installer to the target or equivalent lab machine.
2. Launch the application.
3. Confirm that the serial connection can be opened.
4. Confirm that live display and recording still work.

**Expected result:** The deployed application launches and performs the basic acquisition workflow successfully.

## User Acceptance Test (UAT)

### UAT1 - Basic Researcher Workflow
**Purpose:** Confirm that the application is usable for its intended day-to-day task.  

**Steps:**
1. Open the application.
2. Select the COM port.
3. Connect to the Arduino.
4. Observe live values and graphs.
5. Start recording.
6. Allow data to run briefly.
7. Stop recording.
8. Confirm that a CSV file has been created.
9. Close the application.

**Acceptance criteria:**
- The workflow can be completed without editing code.
- The controls are understandable for a non-developer user.
- The data shown and saved are suitable for the intended use.

**Expected result:** The application supports the basic end-user workflow successfully.
## Non-Functional Stress Test

### NFT1 - Long-Run Logging and Shutdown Stress Test
**Related requirements:** NFR1, NFR4, NFR7  
**Purpose:** Check that the software remains responsive during longer runs and shuts down cleanly while logging. This test specifically targets reliability of acquisition, logging, and cleanup behaviour in the chosen design.

**Steps:**
1. Start acquisition and begin recording.
2. Allow the application to run for an extended period.
3. Observe UI responsiveness during the run.
4. Stop recording.
5. Immediately close the application or perform the normal shutdown workflow.
6. Check the CSV file for completeness and correct closure.
7. Repeat the test if required.

**Expected result:**  
- The UI remains responsive during the run.
- The software shuts down cleanly.
- The CSV file is complete and not truncated.
- No obvious resource or cleanup issue is left behind.


## Recording Results
Each test should record:
- test ID
- date
- tester
- pass / fail
- brief evidence
- defect reference if an issue is found

## Defect Handling
If a test fails:
1. Record the failure clearly.
2. Reproduce the issue if possible.
3. Identify the root cause.
4. Correct the software.
5. Re-run the failed test and any affected related tests.

This supports a structured approach to debugging and demonstrates how testing results are used to make a permanent correction where needed.
