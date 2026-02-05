1. Design Overview

    This document describes the technical design of the Lost Child Tracking System.
    The system uses AI-based face recognition to track a missing child across existing CCTV cameras and assists authorities by identifying the last seen location.

The design focuses on:

# Modularity
# Scalability
# Privacy
# Real-time assistance

2. System Architecture

The system follows a client–server architecture with a separate AI processing module.

High-Level Components:

# Frontend (Admin Dashboard)
# Backend Server (API & Control Logic)
# AI Processing Module
# CCTV Video Source
# Database
# Alert & Notification Module

3. Component Description
3.1 Frontend (Admin Dashboard)

Purpose:
Provides an interface for authorities to interact with the system.

Responsibilities:
# Admin authentication (login)
# Upload missing child photograph
# Select CCTV cameras or video feeds
# Start and stop tracking
# Display last seen location and timestamp
# Show alerts and case status

Technology (example):
# HTML/CSS/JavaScript
# React (optional)

3.2 Backend Server

Purpose:
Acts as the central controller of the system.

Responsibilities:
# User authentication and authorization
# Case management (create, update, close)
# Store temporary child data
# Control video ingestion
# Communicate with AI module
# Send results to frontend

Technology (example):
# Python (Flask / FastAPI)
# REST APIs

3.3 AI Processing Module

Purpose:
Performs face detection and face matching.

Responsibilities:
# Detect faces from CCTV video frames
# Generate face embeddings
# Compare embeddings with the uploaded child’s photo
# Return similarity scores

Algorithms Used:
# Face Detection: CNN-based detector (MTCNN / YOLO)
# Face Embedding: CNN-based embedding model
# Face Matching: Cosine similarity

3.4 CCTV Video Source

Purpose:
Provides video input to the system.

Responsibilities:
# Stream or upload recorded CCTV footage
# Supply frames to backend for processing

Note:
Existing CCTV infrastructure is reused.

3.5 Database

Purpose:
Stores temporary and essential data.

Data Stored:
# Case ID
# Uploaded child photo
# Generated face embedding
# CCTV camera metadata
# Match logs (location & timestamp)

Important:
All data is deleted after case closure.

3.6 Alert & Notification Module

Purpose:
Notifies authorities when a match is found.

Responsibilities:

# Trigger alerts on successful match
# Display alerts on admin dashboard
# Log alert events

4. Data Flow Design

# Admin logs into the system
# Admin uploads missing child’s photo
# Backend creates a new case
# AI module generates face embedding for uploaded photo
# CCTV footage is selected and frames are extracted
# AI module detects faces from frames
# Embeddings are generated for detected faces
# Embeddings are compared with child’s embedding
# On match:
    Location and timestamp are recorded
    Alert is generated

# Admin views results and closes the case
# All data is deleted after closure

5. Face Recognition Design (Simplified)
Step 1: Face Detection

Detect all faces present in a CCTV frame

Step 2: Face Embedding Generation

Convert each face into a numerical vector (embedding)

Step 3: Face Matching

Compare embeddings using cosine similarity

If similarity > threshold → match found

6. Security & Privacy Design

# Only authorized admins can access the system

# Facial data is stored temporarily

# Case data is deleted after closure

# No public access to system

# No biometric data reuse

7. Scalability Design

# Multiple CCTV cameras can be processed independently

# Video processing can be asynchronous

# AI module can be scaled separately if needed

8. Failure Handling

# If CCTV feed is unavailable, system logs the error

# If face is not detected, system continues scanning

# If no match is found, system keeps monitoring

9. Design Assumptions

# CCTV footage quality is sufficient for face detection
# Uploaded photo is clear and frontal

Admin users are trained

10. Design Limitations (Hackathon Scope)

# Real-time processing may be limited
# Uses pre-recorded CCTV for demo

Accuracy depends on image quality
11. Future Enhancements

# Mobile alert system
# Heatmap-based movement visualization
# Integration with city-wide surveillance
# Multi-angle face recognition
