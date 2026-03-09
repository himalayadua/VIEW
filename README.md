# Strands View - Visual Workflow Builder

A visual workflow builder for multi-agent systems using the Strands Agent SDK, featuring AI-powered topology analysis, pattern suggestions, and coordination strategies.

![StrandsView Demo](images/StrandsView.png)

## 🚀 Features

### Visual Workflow Builder
- **Drag & Drop Interface**: Intuitive canvas for building multi-agent workflows
- **Component Library**: Agents, tools, models, and action blocks
- **Real-time Connections**: Visual connections between components
- **Resizable Panels**: cCustomizable layout with resizable code panel

![StrandsView Sample Workflows](images/StrandsView-workflows.png)

### AI-Powered Analysis
- **Topology Analysis**: AI agents analyze network structure and patterns
- **Pattern Suggestions**: Intelligent recommendations for optimization
- **Coordination Strategies**: AI-recommended coordination approaches
- **Real-time Feedback**: Live analysis as you build your workflow

### Code Generation
- **Strands SDK Code**: Generates production-ready Python code
- **Multiple Patterns**: Supports various multi-agent patterns
- **Communication Setup**: Configures proper agent communication
- **Best Practices**: Follows Strands SDK conventions

## 🏗️ Architecture

![StrandsView Architecture](images/StrandsView-architecture.png)

### Frontend (React + TypeScript)
- **React 18** with TypeScript for type safety
- **Zustand** for state management
- **Tailwind CSS** for styling
- **Lucide React** for icons

### Backend (Python + FastAPI)
- **FastAPI** for REST API
- **Strands SDK** for AI agent analysis
- **Pydantic** for data validation
- **Uvicorn** for ASGI server

### AI Agents (Python + Strands)
- **TopologyAnalysisAgent**: Analyzes network structure
- **PatternSuggestionAgent**: Generates optimization suggestions
- **CoordinationStrategyAgent**: Recommends coordination approaches

## 🛠️ Setup & Installation

### Prerequisites
- **Node.js** 18+ and npm
- **Python** 3.8+ and pip
- **Strands SDK** access

### 1. Install Frontend Dependencies
```bash
npm install
```

### 2. Install Python Dependencies
```bash
cd python-agents
pip install -r requirements.txt
```

### 3. Start the Development Servers

**Terminal 1 - Frontend (React)**:
```bash
npm run dev
```

**Terminal 2 - Backend (Python Agents)**:
```bash
npm run start-agents
# or manually: cd python-agents && python -m uvicorn main:app --reload --port 8001
```

### 4. Open the Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8019
- **API Docs**: http://localhost:8019/docs

## 🎯 Usage

### Building Workflows
1. **Add Components**: Drag components from the sidebar to the canvas
2. **Connect Components**: Click and drag between component handles
3. **Configure Components**: Click components to open configuration panels
4. **View Generated Code**: Check the right panel for Strands SDK code

### AI Analysis
1. **Automatic Analysis**: AI agents analyze your topology in real-time
2. **View Suggestions**: Expand the "AI Analysis" panel for recommendations
3. **Apply Suggestions**: Click "Apply" on suggestions to optimize your workflow
4. **Coordination Strategy**: Review AI-recommended coordination approaches


## 🤖 AI Agents

### Topology Analysis Agent
- Analyzes network structure (star, chain, mesh, hierarchical, etc.)
- Calculates confidence scores and network metrics
- Identifies communication patterns and coordination needs

### Pattern Suggestion Agent
- Generates optimization recommendations
- Suggests architectural patterns (Agents as Tools, Swarm, etc.)
- Prioritizes suggestions by impact (high/medium/low)

### Coordination Strategy Agent
- Recommends coordination approaches (centralized, hierarchical, consensus, etc.)
- Defines specific roles and responsibilities
- Provides implementation guidance and trade-off analysis

## 📁 Project Structure

```
strands-view/
├── src/                          # React frontend
│   ├── components/              # React components
│   ├── services/               # API services
│   ├── store/                  # Zustand store
│   ├── types/                  # TypeScript types
│   └── utils/                  # Utility functions
├── python-agents/              # Python backend
│   ├── agents/                 # Strands AI agents
│   │   ├── topology_agent.py   # Topology analysis
│   │   ├── pattern_agent.py    # Pattern suggestions
│   │   └── coordination_agent.py # Coordination strategy
│   ├── main.py                 # FastAPI application
│   └── requirements.txt        # Python dependencies
└── package.json               # Node.js dependencies
```

## 🔧 Configuration

### Environment Variables
```bash
# Python Agents
STRANDS_API_KEY=your-strands-api-key
STRANDS_MODEL=us.anthropic.claude-sonnet-4

# Development
VITE_API_URL=http://localhost:8019
```

### API Endpoints
- `GET /health` - Health check
- `POST /analyze` - Full canvas analysis
- `POST /analyze/topology` - Topology analysis only

## 🚀 Deployment

### Frontend Deployment
```bash
npm run build
# Deploy dist/ folder to your hosting provider
```

### Backend Deployment
```bash
cd python-agents
pip install -r requirements.txt
python -m uvicorn main:app --host 0.0.0.0 --port 8019
```


# Complete Flow Summary
Frontend Chat Message
    ↓
FastAPI /execute-workflow
    ↓
Canvas State Conversion (nodes/edges → internal format)
    ↓
Topology + Coordination Analysis (AI agents)
    ↓
Canvas → Workflow Tasks Conversion
    ├── Extract agents, tools, AWS nodes
    ├── Map UI tools to Strands tools  
    ├── Extract AWS configurations
    ├── AI-select AWS operations from user intent
    └── Build task structure with dependencies
    ↓
Execution Routing Decision
    ├── Single Agent: Direct execution
    │   ├── Create Agent with tools
    │   ├── Execute AWS operations directly
    │   ├── Build context with AWS results
    │   └── Agent analyzes and responds
    └── Multi-Agent: Workflow tool
        ├── Convert to Strands workflow format
        ├── Create workflow with dependencies
        ├── Start workflow execution
        └── Parse workflow results
    ↓
Format Response (ExecutionResponse)
    ↓
Frontend displays agent response + technical data


