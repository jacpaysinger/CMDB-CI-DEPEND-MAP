# CMDB CI Relationships & Service Dependency Mapping

## Overview
This repository demonstrates how Configuration Items (CIs) were explored, related, and validated within the ServiceNow CMDB. The focus is on understanding table inheritance, creating CI relationships, associating hardware CIs to a Service Offering, and validating dependency visibility from an Incident record.

This project builds on previously created Holographic Handheld Device (HHD) CIs and simulates how a platform administrator ensures services, offerings, and hardware devices are properly connected for operational visibility.

## Use Case
As organizations rely on CMDB data for incident impact analysis and service visibility, configuration items must be accurately related across services, offerings, and hardware. Without these relationships, incidents cannot surface meaningful dependency information to support teams.

In this scenario, an administrator validates CI inheritance, creates a suggested relationship between HHD devices and a Service Offering, associates existing devices, and confirms the relationships are usable from the Incident form.

This project simulates real-world CMDB relationship management and service dependency validation.

## Features
- Exploration of CMDB table inheritance using Schema Maps
- Review of CI class hierarchy in CI Class Manager
- Creation of a suggested CI relationship
- Association of HHD CIs to a Service Offering
- Validation of CI visibility from an Incident record
- Dependency view verification

## Technologies Used
- ServiceNow Platform
- Configuration Management Database (CMDB)
- CI Class Manager
- Schema Maps
- Service Offerings
- Incident Management

## Implementation Walkthrough

### Objective
Explore CMDB data structures, create CI relationships between HHD devices and a Service Offering, and verify dependency visibility from an Incident.

### Step 1: Explore HR Case Table Inheritance
The **HR Case** table was accessed from the Tables module and reviewed using the Schema Map.

The schema map confirmed that HR Case extends from the **Task** table, inheriting core task-related fields such as assignment, state, and activity tracking. Specialized HR Case tables were also observed extending from the base HR Case table.

This review reinforced how ServiceNow uses table inheritance to standardize behavior across records.

### Step 2: Explore HHD Table Inheritance
The **Holographic Handheld HHD** table was opened and its Schema Map reviewed.

The schema confirmed that the HHD table extends from:
- Base Configuration Item (cmdb)
- Configuration Item (cmdb_ci)
- Hardware (cmdb_ci_hardware)

By extending these tables, the HHD CI inherited all standard CMDB and hardware attributes while maintaining its own unique fields.


### Step 3: Review CI Hierarchy in CI Class Manager
CI Class Manager was opened and the class hierarchy loaded.

The **Service** class and **Holographic Handheld HHD** class were pinned for easy navigation. This confirmed that HHD is categorized as a Hardware CI and is fully tracked within the CMDB, even though it is accessed through a custom application menu.

### Step 4: Create a Suggested Relationship for HHD
From the Holographic Handheld HHD class, **Suggested Relationships** was selected and a new relationship was created.

The relationship type **Runs (Runs on::Runs)** was selected, with the target class set to **Offering**. This defined that a Service Offering runs on HHD devices.

The relationship was saved and made available for use in CI relationships.

<img width="1890" height="426" alt="Screen Shot 2026-02-02 at 8 41 09 PM" src="https://github.com/user-attachments/assets/026c28c7-dff3-49c2-9493-391e4199c8cc" />

<img width="1890" height="426" alt="Screen Shot 2026-02-02 at 8 42 07 PM" src="https://github.com/user-attachments/assets/f6639bdd-c2d4-418d-924e-3c83957d3740" />

### Step 5: Open the Infinity (HHD) Service Offering
The **Infinity (HHD)** Service Offering record was opened from the Service Offerings module.

From the Related Items section, the Relationship Editor was accessed to manage CI relationships.

### Step 6: Add HHD Devices Using the New Relationship
The **Infinity (HHD) Runs on…** relationship was selected from the available relationships list.

The default filter restricting CIs to UNIX Server was removed, allowing HHD devices and prototypes to be displayed.

All relevant HHD devices and prototypes were selected and added to the Service Offering.

The relationship was saved successfully.

<img width="1890" height="688" alt="Screen Shot 2026-02-02 at 8 47 53 PM" src="https://github.com/user-attachments/assets/3e863832-5e4c-4f52-bb97-f7f83858dd4b" />

### Step 7: Verify CI Relationships on the Service Offering
The Related Items Flat View was reviewed on the Service Offering.

The view confirmed that Infinity (HHD) runs on multiple Holographic Handheld HHD devices, including both production devices and prototypes.

<img width="1890" height="841" alt="Screen Shot 2026-02-02 at 8 49 53 PM" src="https://github.com/user-attachments/assets/94e20b7d-a72a-4b6a-8fb4-23e32899caa2" />

### Step 8: Create a New Incident
A new Incident was created for **Rita Center**, who was experiencing issues with her HHD device.

The Incident was populated with:
- Service: Training
- Service Offering: Infinity (HHD)
- Configuration Item: Rita Center’s HHD device
- Short description: Device fails to cast images
- Pilot: Selected

<img width="1890" height="402" alt="Screen Shot 2026-02-02 at 8 57 23 PM" src="https://github.com/user-attachments/assets/c83344d2-a056-45a1-9407-4cb8d5fd6f42" />

### Step 9: View Dependency Information from the Incident
From the Service field, the **Dependency View** icon was selected.

The dependency view displayed the hierarchy showing:
- Training Service
- Infinity (HHD) Service Offering
- Associated Holographic Handheld HHD devices

This confirmed that CI relationships were functioning as expected.

<img width="1890" height="717" alt="Screen Shot 2026-02-02 at 8 56 33 PM" src="https://github.com/user-attachments/assets/404ad5c7-2440-454a-a7f7-302c750ebf99" />

### Step 10: Submit the Incident
The dependency view was closed and the Incident was submitted.

The Incident now contained full service and CI context, allowing support teams to understand the impact and dependencies related to the device issue.

## Lessons Learned
- CMDB table inheritance ensures consistency across records
- CI Class Manager provides visibility into CI hierarchy and classification
- Suggested Relationships simplify CI association workflows
- Proper CI relationships enable accurate dependency mapping
- Dependency views enhance incident impact analysis and service visibility
