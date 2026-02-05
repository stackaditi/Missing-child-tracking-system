1. Problem Statement

    In large public gatherings such as fairs, festivals, railway stations, and temples, children often get separated from their parents or guardians.
    Current methods rely heavily on manual searching and CCTV monitoring, which is slow, inefficient, and stressful for both authorities and families.
    There is a need for a technology-driven solution that can quickly assist authorities in locating missing children using existing surveillance infrastructure.

2. Objective

# The objective of this project is to build an AI-powered system that helps authorities track a missing child by:

# Using a single uploaded photograph of the child

# Automatically scanning available CCTV camera footage

# Identifying the last seen location of the child

# Reducing response time and manual effort

3. Users / Actors
# Primary User

# Admin / Authority

# Fair management

# Police personnel

# Security control room operator

# Supporting Systems

# CCTV Surveillance System

# AI Face Recognition Module

4. Functional Requirements

The system shall:

FR-1: Allow authorized users (Admin) to log in securely

FR-2: Allow the admin to register a missing child case

FR-3: Allow the admin to upload a photograph of the missing child

FR-4: Allow the admin to select CCTV cameras or video feeds for scanning

FR-5: Extract frames from CCTV footage for analysis

FR-6: Detect human faces from video frames

FR-7: Generate face embeddings for detected faces

FR-8: Compare detected faces with the uploaded child’s photo

FR-9: Identify and record matching instances

FR-10: Display the last seen location and timestamp on the dashboard

FR-11: Generate alerts when a match is found

FR-12: Allow the admin to close a case after the child is found

FR-13: Delete all child-related data after case closure

5. Non-Functional Requirements

The system should:

NFR-1: Process CCTV footage in near real-time

NFR-2: Ensure access control and authorization

NFR-3: Be scalable to support multiple CCTV cameras

NFR-4: Maintain acceptable accuracy in face matching

NFR-5: Provide a simple and intuitive user interface

NFR-6: Ensure system reliability during high-load situations

6. Privacy & Security Requirements

# Facial data shall be stored temporarily only

# Access to the system shall be restricted to authorized personnel

# All case data shall be deleted after case closure

# The system shall not expose personal data to the public

7. Constraints

# The system must use existing CCTV infrastructure

# Limited computation resources due to hackathon environment

# No permanent storage of facial biometric data

# Internet connectivity may vary depending on deployment location

8. Assumptions

# CCTV cameras are functional and accessible

# Uploaded child photograph is of reasonable quality

# Admin users are trained to operate the system

9. Out of Scope

The following features are not included in the current scope:

# Public access for parents or guardians

# Mobile application for citizens

# Predictive behavior analysis

# Emotion or age detection

# Crowd analytics beyond child tracking

10. Success Criteria

# The project will be considered successful if:

# The system can match a child’s face from CCTV footage using a single image

# The system can identify and display the last seen location

# The demo clearly shows the end-to-end tracking flow

# Privacy and data deletion mechanisms are demonstrated
