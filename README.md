# VectorShift Frontend Technical Assessment

A robust, node-based pipeline builder application developed as part of the VectorShift technical interview process. This application allows users to design data processing pipelines using a drag-and-drop interface, with real-time validation powered by a Python backend.

## 🚀 Key Features

### 1. Node Abstraction Architecture
- Implemented a reusable `BaseNode` component to eliminate code duplication and ensure UI consistency.
- Created 5 new specialized nodes (**Transform, Filter, Merge, Validation, Template**) demonstrating the flexibility of the abstraction.
- Unified styling across all node types using a clean, modular design.

### 2. Intelligent Text Node
- **Dynamic Resizing:** The text area automatically adjusts its height based on the content entered by the user.
- **Variable Support:** Detects variables enclosed in double curly brackets (e.g., `{{ input_data }}`) using Regex and dynamically creates new input handles for them on the node.

### 3. Backend Integration & Validation
- **FastAPI Backend:** Built a lightweight backend to handle pipeline analysis requests.
- **DAG Detection:** Utilizes the `networkx` library to strictly verify if the constructed pipeline forms a Directed Acyclic Graph (DAG).
- **Metric Calculation:** Accurately counts nodes and edges and returns the analysis to the frontend.

### 4. Modern Tech Stack
- **Frontend:** React.js, React Flow, Zustand (State Management).
- **Backend:** Python, FastAPI, NetworkX.
- **Styling:** Custom CSS with a focus on usability and clean aesthetics.

---

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v18+)
- Python (v3.8+)

### 1. Frontend Setup
Navigate to the frontend directory and install dependencies:

```bash
cd frontend
npm install
npm start


### 2. Backend Setup
Navigate to the backend directory and run the server:

cd backend
pip install -r requirements.txt
# If requirements.txt is missing, you can install manually:
# pip install fastapi uvicorn networkx
python -m uvicorn main:app --reload

Usage Guide
Create Nodes: Drag nodes from the toolbar (Input, LLM, Text, Transform, etc.) onto the canvas.

Connect: Link nodes by dragging connections from source handles (right) to target handles (left).

Use Variables: In a "Text" node, type {{ my_var }} to instantly generate a new connection handle.

Submit: Click the "Submit" button to send the pipeline structure to the backend.

Review: Receive an alert confirming the number of nodes, edges, and whether the pipeline is a valid DAG.


Project Structure
├── frontend/
│   ├── src/
│   │   ├── nodes/          # Custom Node Components
│   │   │   ├── BaseNode.js # Core Abstraction Layer
│   │   │   ├── textNode.js # Logic for variables & resizing
│   │   │   └── ...
│   │   ├── store.js        # Zustand State Management
│   │   ├── submit.js       # API Integration Logic
│   │   └── ...
├── backend/
│   ├── main.py             # FastAPI App & DAG Logic
└── README.md
