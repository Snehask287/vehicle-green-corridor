System Design Document
Vehicle Green Corridor System
Project Lead

Sneha S Kulkarni

Team Members

Sneha – Project Leader / System Design

Yogesh – Frontend Developer

Harsha – Backend Developer

AK – AI/ML Engineer

1. Project Overview

The Vehicle Green Corridor System is designed to help emergency vehicles like ambulances move through traffic quickly by creating a dynamic green traffic corridor.

The system detects an emergency vehicle and automatically:

Calculates the fastest route

Predicts traffic congestion

Sends instructions to traffic signals

Notifies nearby vehicles

This reduces ambulance delay and saves lives.

2. System Architecture

The system is divided into three main layers.

Frontend  →  Backend  →  AI Engine
Frontend

User interface for monitoring emergency vehicles.

Used by:

Traffic authorities

Emergency services

Features:

Map visualization

Ambulance tracking

Route display

Traffic status

Technology:

React.js
Google Maps API
Backend

Handles system logic and communication.

Responsibilities:

Emergency request handling

Traffic signal control

Data storage

Communication with AI model

Technology:

Node.js
Express.js
MongoDB
REST APIs
AI / ML Layer

Responsible for traffic prediction and route optimization.

Functions:

Predict traffic congestion

Recommend best route

Update routes dynamically

Technology:

Python
Scikit-learn
Random Forest / Gradient Boosting
3. System Workflow
Step 1

Emergency vehicle sends request.

Ambulance → Backend
Step 2

Backend sends location data to AI engine.

Backend → AI model
Step 3

AI calculates fastest route.

AI → Backend
Step 4

Backend sends route to frontend.

Backend → Frontend
Step 5

Traffic lights on route are turned green sequentially.

4. Core Features
1. Emergency Vehicle Tracking

Tracks ambulance in real time.

Tools:

GPS
Google Maps API
2. Smart Route Optimization

AI finds fastest route based on:

traffic density

accidents

road blockage

3. Dynamic Traffic Signal Control

Traffic lights change automatically for ambulance path.

4. Traffic Prediction

AI predicts congestion using historical traffic data.

5. Database Design
Collections
Emergency Sessions
session_id
vehicle_id
start_location
destination
route
status
timestamp
Traffic Data
road_id
traffic_density
avg_speed
timestamp
6. API Structure
Emergency Request API
POST /api/emergency/start

Request

vehicle_id
current_location
destination
Route API
GET /api/route

Returns optimized route.

Traffic Update API
POST /api/traffic/update

Updates traffic density.

7. Folder Structure
vehicle-green-corridor

frontend/
    components
    pages
    services

backend/
    controllers
    routes
    models
    server.js

ai/
    model.py
    traffic_prediction.py

docs/
    architecture
    team
    planning
8. Development Roadmap
Phase 1

Project setup
GitHub repo
Folder structure

Phase 2

Frontend map interface
Backend API setup

Phase 3

AI traffic prediction model

Phase 4

System integration

Phase 5

Testing and prototype demo

9. Future Improvements

IoT traffic light integration

Smart city integration

Live CCTV traffic analysis