
---

# Development Roadmap (4 Weeks)

## Week 1 — Project Setup & Foundations

Goal: **Make sure all components run independently**

### Frontend (Yogesh)

Tasks:

* Setup React project
* Install dependencies
* Integrate Google Maps API
* Display map on screen

Expected result:

```
Map visible in browser
```

---

### Backend (Harsha)

Tasks:

* Setup Node.js project
* Install Express
* Create server
* Setup MongoDB connection
* Create basic API routes

Expected result:

```
Server running on localhost
Basic API responding
```

Example API:

```
GET /api/test
```

---

### AI (AK)

Tasks:

* Setup Python environment
* Install libraries

```
numpy
pandas
scikit-learn
```

* Implement route algorithm

Start with:

```
Dijkstra Algorithm
```

Expected result:

```
Route optimization script working
```

---

### Leader (Sneha)

Tasks:

* Monitor GitHub repo
* Check everyone commits code
* Review documentation
* Make sure folder structure stays clean

---

# Week 2 — Core Feature Development

Goal: **Build the main system features**

### Frontend

Tasks:

* Ambulance marker on map
* Route line visualization
* Traffic color indicators

Traffic colors:

```
Green → Low traffic
Yellow → Medium traffic
Red → Heavy traffic
```

---

### Backend

Tasks:

Create APIs:

```
POST /api/emergency/start
GET /api/route
POST /api/traffic/update
```

Also:

* Store emergency sessions
* Store traffic data

---

### AI

Tasks:

* Improve route optimization
* Add traffic prediction
* Simulate traffic data

Output should include:

```
best_route
estimated_time
traffic_density
```

---

### Leader

Tasks:

* Ensure backend and AI communicate
* Review frontend UI
* Maintain documentation

---

# Week 3 — Integration

Goal: **Connect all modules**

System flow becomes:

```
Frontend
   ↓
Backend API
   ↓
AI Engine
   ↓
Optimized Route
   ↓
Frontend Map Display
```

---

### Frontend

Tasks:

* Call backend APIs
* Display optimized route
* Update ambulance position

---

### Backend

Tasks:

* Send route request to AI
* Receive optimized route
* Send route to frontend

---

### AI

Tasks:

* Provide route through API or script

Example output:

```
{
 route: [...coordinates],
 time: 12 minutes
}
```

---

### Leader

Tasks:

* Test complete system
* Fix integration issues

---

# Week 4 — Testing & Demo Preparation

Goal: **Prepare working prototype**

### Frontend

Improve UI:

* Clean dashboard
* Better route display

---

### Backend

Add:

```
Error handling
Data validation
```

---

### AI

Improve:

```
Prediction accuracy
Route optimization
```

---

### Leader

Tasks:

* Final testing
* Prepare presentation
* Create system demo

---

# Final Expected System

```
Ambulance enters location
        ↓
System predicts traffic
        ↓
AI calculates fastest route
        ↓
Backend processes route
        ↓
Frontend displays route
        ↓
Traffic signals adjusted
```

---

# Final Deliverables

Your team should produce:

```
Working prototype
System documentation
Architecture design
GitHub repository
Project presentation
```

