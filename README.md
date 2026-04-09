# SmartCity Digital Twin for Traffic Optimization 🏙️

A production-ready full-stack AI system that simulates a metropolitan transportation network with real-time simulated data and reinforcement learning to optimize traffic flows, thereby minimizing commute times and reducing carbon emissions.

## Architecture

This project is built using a Microservices Architecture:
- **Backend**: FastAPI (Python 3.11), providing a high-performance simulation engine via a NetworkX graph, executing Reinforcement Learning actions through an embedded PyTorch DQN.
- **Frontend**: React + Vite (Node 20), featuring a highly aesthetic dark-mode glassmorphic dashboard showcasing real-time visualizations utilizing WebSockets, CSS Grid, and Recharts.
- **DevOps**: Fully containerized with Docker, capable of spinning up via a single Docker Compose command.

## Repository Structure

```text
c:\Users\sudha\OneDrive\Desktop\project\smartcity
├── backend/
│   ├── app/
│   │   ├── api/            # API endpoints
│   │   ├── models/         # Pydantic/SQLAlchemy models
│   │   ├── rl_agent/       # dqn.py (PyTorch state-action decisions)
│   │   ├── routing/        # astar.py (Optional routing algorithms)
│   │   ├── simulation/     # engine.py (Simulation loop and NetworkX graph)
│   │   └── main.py         # FastAPI App & WebSocket Gateway
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.jsx         # Main Frontend Dashboard Component
│   │   ├── index.css       # Design System & Styling
│   │   └── main.jsx        # React root
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── Dockerfile
└── docker-compose.yml
```

## Setup & Deployment 🚀

Since local node/npm might not be installed in some environments, the entire stack can be launched universally via Docker Compose.

### Requirements:
- Docker
- Docker Compose

### Step 1: Start the services

Navigate to the project root directory and run:

```bash
docker-compose up --build
```

### Step 2: Access the Dashboard
Open your local browser to:
[http://localhost:3000](http://localhost:3000)

### Step 3: Access Backend API Docs
Open your local browser to Swagger UI:
[http://localhost:8000/docs](http://localhost:8000/docs)

## Key Features Implemented:
1. **Real-time WebSockets**: Streams live city state (cars moving, lights changing) from PyTorch to React at 5Hz.
2. **Deep Q-Learning Agent**: Embedded PyTorch agent dynamically evaluating grid capacity and deciding traffic phase logic.
3. **Advanced CSS Aesthetics**: Glassmorphic dark panel UI, animated icons, custom metric cards, live animated vehicles dropping shadows.
4. **Graph-based Simulation**: Vehicles autonomously selecting edges, traversing nodes, and halting at dynamically controlled RED lights.
