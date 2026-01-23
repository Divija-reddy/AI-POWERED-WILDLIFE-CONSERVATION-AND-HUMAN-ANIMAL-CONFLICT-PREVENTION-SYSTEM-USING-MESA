# AI-POWERED-WILDLIFE-CONSERVATION-AND-HUMAN-ANIMAL-CONFLICT-PREVENTION-SYSTEM-USING-MESA
AI-powered wildlife conservation system that uses MESA agent-based modeling, real-time A* pathfinding, and a web interface to simulate and prevent human–animal conflict. Includes intelligent agents, village-zone detection, and live movement visualization.

This project was developed as part of the **3rd Semester End-Semester Project**
to explore **Artificial Intelligence concepts, multi-agent systems, and simulation-based modeling**.

The system simulates a smart forest environment where intelligent agents interact
to help study wildlife conservation and prevent human–animal conflicts near villages.

##  Project Overview

Human–animal conflict and wildlife poaching are serious problems in forest-adjacent regions.
Traditional monitoring systems are often manual and reactive.

This project presents a **virtual forest simulation** using AI-driven agents that model
animals, rangers, poachers, and surveillance cameras.  
The system detects threats and automatically responds using intelligent decision-making
and shortest-path logic.

---

## Objectives

- Simulate realistic animal movement and behavior
- Detect dangerous animals near village zones
- Identify poaching activities inside forest regions
- Automatically dispatch rangers to threats
- Visualize the entire system in real time

---

## System Architecture

### Backend (Python + Mesa + Flask)
- Multi-agent simulation environment
- Agents for animals, rangers, poachers, and cameras
- Simulation updates at fixed time steps
- A* pathfinding logic for ranger response
- REST APIs to control and monitor the simulation

### Frontend (React.js)
- Real-time visualization using HTML Canvas
- Live movement of animals, rangers, and poachers
- Alert dashboard for detected threats
- Display of species information and system statistics

---

## Agents in the System

- **Animal Agents**  
  Simulate natural movement, herding behavior, predator avoidance, and roaming

- **Camera Agents**  
  Detect dangerous animals near villages and poachers inside forest areas

- **Poacher Agents**  
  Move stealthily inside forest zones and trigger alerts when detected

- **Ranger Agents**  
  Automatically selected and guided using A* pathfinding to respond to threats

---

##  Real-World Data Integration

The project integrates data from the **GBIF (Global Biodiversity Information Facility) API**
to fetch real species occurrence information.  
This makes the simulation more realistic and data-driven.

---

## 🛠️ Technologies Used

- Python
- Mesa (Multi-Agent Simulation)
- Flask (Backend API)
- React.js (Frontend UI)
- JavaScript
- HTML Canvas
- GBIF API

---

## Project Structure

project-root/
│
├── backend/ # Mesa simulation and Flask APIs
├── frontend/ # React-based visualization
├── README.md
└── requirements.txt


---

## How to Run the Project

This project consists of a **Python-based backend simulation**
and a **React-based frontend visualization**.

### Prerequisites
- Python 3.x installed
- Node.js installed
- Basic knowledge of terminal / command prompt

---

### Step 1: Run the Backend (Mesa Simulation)

1. Open a terminal / command prompt  
2. Navigate to the backend folder:
cd backend

3. Install required Python libraries:
pip install mesa flask flask-cors numpy requests

4. Start the backend server:
python mesa_backend.py


The backend will start running at:
http://localhost:5000


⚠️ Keep this terminal running.

---

### Step 2: Run the Frontend (React Visualization)

1. Open a **new terminal**
2. Navigate to the frontend folder:
cd frontend

3. Install dependencies:
npm install

4. Start the React application:
npm start


The application will open in the browser at:
http://localhost:3000


---

### Step 3: Using the Simulation

- Login using any username and password
- Click **Start** to begin the simulation
- Observe:
  - Animal movement and behavior
  - Poacher detection
  - Ranger response using A* pathfinding
  - Real-time alerts and statistics
- Use **Pause / Reload** buttons to control the simulation

---

## Academic Context

- **Course**: Artificial Intelligence 
- **Semester**: 3rd Semester
- **Project Type**: End-Semester Course Project

---

##  Conclusion

This project demonstrates how **AI-driven multi-agent systems**
can be used to model complex real-world problems such as
wildlife conservation and human–animal conflict prevention.

It highlights the importance of simulation, intelligent decision-making,
and visualization in understanding and addressing environmental challenges.
