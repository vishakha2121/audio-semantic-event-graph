# Audio Semantic Event Graph
### AI-Powered Audio Understanding, Semantic Event Extraction & Temporal Knowledge Graph Generation

<p align="center">

**Transforming Raw Audio into Structured Intelligence**

</p>

---

## 1. Project Overview

**Audio Semantic Event Graph** is an AI-powered audio understanding and semantic intelligence platform designed to transform unstructured audio recordings into structured, meaningful, and interconnected representations of real-world events.

Traditional audio processing systems primarily focus on converting speech into text. However, understanding an audio recording requires more than transcription. It involves identifying what happened, understanding who performed an action, recognizing relationships between events, analyzing temporal sequences, and extracting contextual information.

This project addresses that challenge by introducing an intelligent audio-to-semantic-event processing pipeline powered by Google's Gemini API.

The system processes audio recordings and converts them into structured representations containing:

- Audio transcripts and descriptions.
- Semantic events and activities.
- Actors and associated actions.
- Objects and entities involved in events.
- Temporal relationships between events.
- Contextual information and scene descriptions.
- Structured graph nodes and relationships.
- Searchable semantic representations.

The extracted information is organized into an interconnected semantic graph that makes complex audio information easier to explore, understand, query, and analyze.

The platform combines AI-powered semantic extraction, temporal reasoning, graph construction, relational data storage, and interactive visualization within a modern full-stack web application.

### Core Concept

**Raw Audio → Audio Understanding → Semantic Extraction → Event Identification → Temporal Analysis → Knowledge Graph → Interactive Intelligence**

The ultimate goal is to move beyond speech recognition and develop a system capable of understanding the semantic structure of audio events.

---

## 2. Problem Statement

Audio recordings contain valuable information about activities, interactions, events, and environmental situations.

However, conventional audio-processing applications often produce only transcripts or basic classifications.

A transcript does not automatically explain:

- What events occurred during the recording.
- Which person or entity performed a particular action.
- What objects were involved.
- Which event happened before another event.
- Whether multiple actions occurred simultaneously.
- How different events are connected.
- What contextual information explains the recording.
- How users can retrieve specific events without manually reviewing the entire audio.

For example, consider an audio recording containing the following interaction:

"A person enters a room, opens a door, places a bag on the table, and starts speaking to another person."

A conventional transcription system might return the spoken words while missing the complete sequence of physical activities.

An intelligent semantic processing system should instead identify:

1. A person entering a room.
2. A door-opening action.
3. A bag-placement event.
4. An interaction between two people.
5. The temporal ordering of these activities.
6. The contextual relationship between the identified events.

Audio Semantic Event Graph aims to represent this information in a structured and interconnected format.

---

## 3. Project Objectives

The primary objectives are:

1. Develop an intelligent audio ingestion and processing pipeline.
2. Extract meaningful semantic events from audio recordings.
3. Identify actors, actions, and associated objects.
4. Analyze temporal relationships between extracted events.
5. Generate contextual representations of audio recordings.
6. Convert extracted information into structured graph nodes and edges.
7. Store audio metadata and semantic information in a relational database.
8. Provide interactive graph visualization.
9. Enable event-level exploration and semantic searching.
10. Develop a responsive web interface for audio intelligence analysis.

### Expected Outcomes

The completed application should provide:

- Automated audio analysis.
- Structured event extraction.
- Action and actor identification.
- Temporal event organization.
- Context-aware audio understanding.
- Interactive semantic graph visualization.
- Searchable audio intelligence.
- Persistent storage of processing results.

---

## 4. Key Features

### 4.1 Audio Upload and Management

Users can upload audio recordings through an interactive web interface.

Supported formats are intended to include:

- WAV
- MP3
- M4A
- Other formats supported by the configured audio-processing pipeline.

Core functionality:

- Drag-and-drop audio uploading.
- File validation.
- File metadata extraction.
- Audio duration identification.
- Upload status tracking.
- Audio library management.
- Audio playback.
- Audio deletion.

### 4.2 AI-Powered Audio Understanding

The system uses Google's Gemini API to analyze audio content.

Instead of depending entirely on locally hosted large AI models, the project delegates computationally intensive AI analysis to an external API.

This approach is particularly useful for CPU-only development environments.

The AI processing pipeline can identify:

- Audio content and its meaning.
- Relevant events.
- Actions and activities.
- Actors and entities.
- Contextual information.
- Relationships between identified events.

### 4.3 Semantic Event Extraction

Semantic event extraction identifies meaningful occurrences within an audio recording.

Each event can contain:

- Event ID.
- Event name.
- Description.
- Start timestamp.
- End timestamp.
- Confidence score.
- Associated actors.
- Related actions.

Example:

```json
{
  "name": "Door Opening",
  "description": "A person opens the room door.",
  "timestamp_start": 4.2,
  "timestamp_end": 6.8,
  "confidence": 0.94
}
```

The example represents the intended output structure rather than a guaranteed AI prediction.

### 4.4 Action Recognition and Extraction

Actions describe what an identified actor does within an event.

The system organizes actions using three primary semantic components:

- Actor: Who performed the action?
- Verb: What action was performed?
- Object: What entity was involved?

Example:

```json
{
  "actor": "Person A",
  "verb": "opens",
  "object": "door",
  "event_ref": "event_001"
}
```

This representation makes extracted actions easier to search and connect with other semantic entities.

### 4.5 Temporal Relationship Analysis

Understanding event order is essential for reconstructing the meaning of an audio recording.

The temporal analyzer identifies relationships such as:

- Before
- After
- During

Example:

```json
{
  "from": "event_001",
  "to": "event_002",
  "type": "before"
}
```

These relationships allow the system to represent how events are organized over time.

### 4.6 Contextual Understanding

The contextual analysis component generates a higher-level interpretation of the recording.

It can organize information into:

- Setting.
- Mood.
- Topic.
- Overall summary.

Example:

```json
{
  "setting": "Indoor environment",
  "mood": "Conversational",
  "topic": "Daily activities",
  "summary": "The recording describes a sequence of activities involving two people."
}
```

Contextual information provides additional meaning beyond individual events.

### 4.7 Semantic Knowledge Graph Generation

One of the most important components of this project is semantic graph generation.

The graph builder converts extracted events, actions, and contextual entities into nodes and relationships.

**Graph Nodes:**

- Event nodes.
- Action nodes.
- Context nodes.

**Graph Edges:**

- Temporal relationships.
- Event-action associations.
- Contextual relationships.

The graph provides a structured representation of the information extracted from audio.

### 4.8 Interactive Graph Visualization

The frontend provides an interactive graph interface using React and react-force-graph-2d.

Users can:

- Explore graph nodes.
- Understand relationships between events.
- Zoom and pan.
- Filter graph information.
- Select individual nodes.
- View node details.
- Explore connected relationships.

### 4.9 Semantic Search

The semantic search component enables users to retrieve relevant information from processed audio recordings.

Example queries:

- What happened after the door opened?
- Which actions involved a person?
- What events occurred during the conversation?
- Show events related to a particular object.
- Find activities associated with a specific recording.

The search service can use embeddings and semantic similarity when implemented, with retrieval results ranked by relevance.

### 4.10 Dashboard and Analytics

The dashboard provides an overview of the processed audio collection.

Potential dashboard metrics include:

- Total uploaded audio files.
- Successfully processed recordings.
- Total extracted events.
- Total identified actions.
- Total contextual representations.
- Recent processing activities.

These statistics are calculated from the actual database records.

---

## 5. System Architecture

The application follows a modular full-stack architecture.

### High-Level Architecture

```text
                    USER
                      |
                      |
              REACT FRONTEND
                      |
             Axios API Client
                      |
                      |
              FASTAPI BACKEND
                      |
          -----------------------
          |          |          |
      Audio API  Process API  Search API
          |          |          |
          -----------------------
                      |
                SERVICE LAYER
                      |
       --------------------------------
       |              |               |
 Audio Service  Semantic Service  Context Service
       |              |               |
       |         Gemini API           |
       |              |               |
       |       Event Extraction       |
       |       Action Extraction      |
       |       Context Extraction     |
       |       Temporal Analysis      |
       |              |               |
       --------------------------------
                      |
                GRAPH BUILDER
                      |
               GRAPH NODES
               GRAPH EDGES
                      |
                      |
               SQLALCHEMY ORM
                      |
                   SQLITE
                      |
       --------------------------------
       |              |               |
   Audio Data     Event Data      Graph Data
```

### Architectural Components

**Frontend Layer**

Responsible for user interaction, audio uploads, dashboard presentation, event exploration, graph visualization, and semantic search.

**API Layer**

Provides REST endpoints that connect frontend operations with backend services.

**Service Layer**

Contains the primary business logic for audio processing, transcription, semantic extraction, contextual understanding, temporal analysis, and graph generation.

**AI Integration Layer**

Communicates with Google's Gemini API for AI-powered audio understanding and structured semantic extraction.

**Graph Processing Layer**

Transforms extracted semantic information into graph nodes and edges.

**Persistence Layer**

Uses SQLAlchemy and SQLite to store uploaded audio metadata and extracted semantic information.

---

## 6. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Frontend Framework | React.js |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS |
| Programming Language - Frontend | JavaScript |
| AI Integration | Google Gemini API |
| AI Processing | Multimodal AI |
| Speech Processing | Gemini / Optional Whisper |
| Database | SQLite |
| ORM | SQLAlchemy |
| Data Validation | Pydantic |
| API Communication | REST API |
| HTTP Client | Axios |
| Graph Visualization | react-force-graph-2d |
| Animations | Framer Motion |
| Routing | React Router |
| Notifications | React Hot Toast |
| Icons | Lucide React |
| Configuration | Python Dotenv |
| Audio Utilities | FFmpeg |
| API Testing | Postman / Swagger UI |
| Version Control | Git |
| Repository Hosting | GitHub |

### Why These Technologies?

**Python**

Provides a mature ecosystem for AI integration, audio processing, data transformation, and backend development.

**FastAPI**

Offers request validation, asynchronous endpoint support, automatic API documentation, and a clean application structure.

**React**

Enables reusable UI components and dynamic interfaces.

**Vite**

Provides a fast development environment and optimized frontend build process.

**Google Gemini API**

Handles AI-intensive audio understanding and semantic extraction without requiring a locally hosted GPU-based language model.

**SQLite**

Provides lightweight persistent storage without requiring a separate database server.

**SQLAlchemy**

Provides ORM-based database access and model management.

**react-force-graph-2d**

Enables interactive visualization of semantic graph structures.

---

## 7. CPU-Only Processing Strategy

This project is designed to be developed and tested on standard CPU-based laptops.

It does not require a dedicated NVIDIA GPU.

### Why Gemini API?

Large AI models can require significant computational resources when executed locally.

Running such models locally can introduce challenges involving:

- GPU memory requirements.
- Model downloads.
- Hardware compatibility.
- Processing latency.
- Local resource consumption.

To simplify development, the project uses Gemini API for computationally intensive AI tasks.

### Processing Strategy

1. Upload the audio recording.
2. Validate the file.
3. Send the audio to the configured Gemini model.
4. Request structured semantic extraction.
5. Validate the returned response.
6. Build semantic graph data.
7. Save the results in SQLite.
8. Display the results through React.

### Optional Whisper Integration

Whisper can be integrated as an alternative transcription component.

For CPU-based environments, smaller Whisper models can be considered.

However, Gemini-based multimodal audio understanding is the preferred initial implementation because it avoids requiring a locally hosted speech-processing model.

API model names and capabilities should be configured according to the currently supported Gemini models.

---

## 8. Complete Project Structure

```text
audio-semantic-event-graph/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   ├── config.py
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── audio.py
│   │   │   ├── event.py
│   │   │   ├── action.py
│   │   │   ├── temporal.py
│   │   │   ├── context.py
│   │   │   └── graph.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── audio_schema.py
│   │   │   ├── event_schema.py
│   │   │   ├── action_schema.py
│   │   │   ├── temporal_schema.py
│   │   │   ├── context_schema.py
│   │   │   └── graph_schema.py
│   │   │
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── audio_routes.py
│   │   │   ├── processing_routes.py
│   │   │   ├── event_routes.py
│   │   │   ├── graph_routes.py
│   │   │   ├── search_routes.py
│   │   │   └── health_routes.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── audio_service.py
│   │   │   ├── transcription_service.py
│   │   │   ├── semantic_service.py
│   │   │   ├── graph_builder.py
│   │   │   ├── temporal_analyzer.py
│   │   │   ├── context_service.py
│   │   │   └── search_service.py
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_client.py
│   │   │   ├── audio_utils.py
│   │   │   ├── file_utils.py
│   │   │   ├── logger.py
│   │   │   └── exceptions.py
│   │   │
│   │   ├── db/
│   │   │   ├── __init__.py
│   │   │   ├── database.py
│   │   │   ├── base.py
│   │   │   └── init_db.py
│   │   │
│   │   └── middleware/
│   │       ├── __init__.py
│   │       ├── cors.py
│   │       └── error_handler.py
│   │
│   ├── uploads/
│   │   └── .gitkeep
│   │
│   ├── migrations/
│   │   └── .gitkeep
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_audio_routes.py
│       ├── test_semantic_service.py
│       └── test_graph_builder.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── audioApi.js
│       │   ├── eventApi.js
│       │   ├── graphApi.js
│       │   └── searchApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Navbar.jsx
│       │   │   ├── Sidebar.jsx
│       │   │   ├── Footer.jsx
│       │   │   └── Layout.jsx
│       │   │
│       │   ├── audio/
│       │   │   ├── AudioUploader.jsx
│       │   │   ├── AudioPlayer.jsx
│       │   │   ├── AudioList.jsx
│       │   │   └── AudioCard.jsx
│       │   │
│       │   ├── graph/
│       │   │   ├── EventGraph.jsx
│       │   │   ├── GraphControls.jsx
│       │   │   ├── NodeDetails.jsx
│       │   │   └── GraphLegend.jsx
│       │   │
│       │   ├── events/
│       │   │   ├── EventTimeline.jsx
│       │   │   ├── EventList.jsx
│       │   │   ├── EventCard.jsx
│       │   │   └── EventFilters.jsx
│       │   │
│       │   ├── actions/
│       │   │   ├── ActionList.jsx
│       │   │   └── ActionCard.jsx
│       │   │
│       │   ├── context/
│       │   │   ├── ContextPanel.jsx
│       │   │   └── ContextCard.jsx
│       │   │
│       │   ├── search/
│       │   │   ├── SemanticSearch.jsx
│       │   │   └── SearchResults.jsx
│       │   │
│       │   └── ui/
│       │       ├── Button.jsx
│       │       ├── Card.jsx
│       │       ├── Badge.jsx
│       │       ├── Modal.jsx
│       │       ├── Spinner.jsx
│       │       ├── Toast.jsx
│       │       ├── Tabs.jsx
│       │       └── EmptyState.jsx
│       │
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── UploadPage.jsx
│       │   ├── GraphPage.jsx
│       │   ├── EventsPage.jsx
│       │   ├── SearchPage.jsx
│       │   └── NotFound.jsx
│       │
│       ├── hooks/
│       │   ├── useAudio.js
│       │   ├── useEvents.js
│       │   ├── useGraph.js
│       │   ├── useSearch.js
│       │   └── useToast.js
│       │
│       ├── context/
│       │   ├── AudioContext.jsx
│       │   └── ThemeContext.jsx
│       │
│       ├── utils/
│       │   ├── formatTime.js
│       │   ├── graphHelpers.js
│       │   └── constants.js
│       │
│       └── styles/
│           └── animations.css
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── ER_diagram.md
│
└── docs/
    ├── API.md
    ├── ARCHITECTURE.md
    ├── SETUP.md
    └── screenshots/
        └── .gitkeep
```

---

## 9. Backend Architecture

The backend is responsible for handling audio uploads, communicating with AI services, extracting semantic information, managing graph structures, and providing API endpoints.

### 9.1 Application Configuration

`config.py`

Manages:

- Environment variables.
- Gemini API credentials.
- Database configuration.
- Upload directories.
- File-size restrictions.
- Application settings.

Sensitive credentials are loaded from environment variables rather than hardcoded into application files.

### 9.2 Audio Service

`audio_service.py`

Responsibilities:

- Audio file validation.
- File storage.
- Metadata extraction.
- Audio record creation.
- Audio retrieval.
- Audio deletion.

### 9.3 Transcription Service

`transcription_service.py`

Responsible for converting audio content into text when a separate transcription stage is required.

Possible implementations:

- Gemini-based audio understanding.
- Whisper-based local transcription.
- Audio preprocessing through FFmpeg.

### 9.4 Semantic Service

`semantic_service.py`

This is one of the central components of the entire application.

It communicates with Gemini to extract structured semantic information.

Its responsibilities include:

- Preparing prompts.
- Sending audio or transcript information.
- Extracting semantic events.
- Identifying actions and actors.
- Extracting contextual representations.
- Identifying temporal relationships.
- Parsing structured JSON responses.
- Handling AI response validation.

### 9.5 Temporal Analyzer

`temporal_analyzer.py`

Analyzes relationships between identified events.

The service organizes events according to their temporal information and generates relationships such as before, after, and during.

### 9.6 Graph Builder

`graph_builder.py`

Converts extracted semantic data into a graph representation.

Responsibilities:

- Creating event nodes.
- Creating action nodes.
- Creating context nodes.
- Generating relationships.
- Linking graph nodes to database records.
- Producing frontend-compatible graph data.

### 9.7 Context Service

`context_service.py`

Organizes contextual information associated with audio recordings.

It manages setting, mood, topic, and overall summaries.

### 9.8 Search Service

`search_service.py`

Provides semantic retrieval functionality across processed recordings.

It can support keyword-based retrieval initially and embedding-based semantic similarity as an extended implementation.

---

## 10. Database Architecture

The application uses SQLite as its primary relational database.

SQLAlchemy manages database models, relationships, and queries.

### 10.1 Audio Files Table

Stores uploaded audio metadata.

| Column | Description |
|---|---|
| id | Unique audio identifier |
| filename | Original file name |
| path | Stored audio location |
| duration | Audio duration |
| transcript | Extracted transcript |
| status | Processing status |

### 10.2 Events Table

Stores extracted semantic events.

| Column | Description |
|---|---|
| id | Unique event identifier |
| audio_id | Associated audio record |
| name | Event name |
| description | Event description |
| timestamp_start | Event starting time |
| timestamp_end | Event ending time |
| confidence | Extraction confidence |

### 10.3 Actions Table

Stores actions associated with events.

| Column | Description |
|---|---|
| id | Unique action identifier |
| event_id | Associated event |
| actor | Action performer |
| verb | Identified action |
| object | Related object |

### 10.4 Temporal Relations Table

Stores relationships between events.

| Column | Description |
|---|---|
| id | Unique relationship identifier |
| from_event_id | Source event |
| to_event_id | Target event |
| relation_type | before, after, during |

### 10.5 Contexts Table

Stores contextual representations.

| Column | Description |
|---|---|
| id | Unique context identifier |
| audio_id | Associated audio |
| setting | Environmental setting |
| mood | Contextual mood |
| topic | Main topic |
| summary | Overall summary |

### 10.6 Graph Nodes Table

Stores graph entities.

| Column | Description |
|---|---|
| id | Unique node identifier |
| audio_id | Associated recording |
| node_type | event, action, context |
| ref_id | Referenced database entity |
| label | Node display label |

### 10.7 Graph Edges Table

Stores graph relationships.

| Column | Description |
|---|---|
| id | Unique edge identifier |
| audio_id | Associated recording |
| source_node_id | Source graph node |
| target_node_id | Target graph node |
| edge_type | Relationship category |
| label | Relationship description |

### Database Design Principles

- Use unique identifiers for database records.
- Maintain relationships through foreign keys.
- Associate extracted information with its original audio.
- Avoid storing sensitive API credentials in database records.
- Validate references before creating graph edges.
- Preserve the original audio metadata for traceability.

---

## 11. AI Semantic Extraction Pipeline

The semantic extraction pipeline converts raw audio information into structured JSON.

### Processing Stages

**Stage 1: Audio Input**

The user uploads an audio recording.

**Stage 2: Audio Validation**

The backend checks the file format, size, and accessibility.

**Stage 3: Audio Understanding**

The configured Gemini model receives the audio or processed transcript.

**Stage 4: Event Extraction**

The AI identifies meaningful events and their descriptions.

**Stage 5: Action Extraction**

The system identifies actors, verbs, objects, and event references.

**Stage 6: Temporal Analysis**

The system identifies relationships between events.

**Stage 7: Contextual Extraction**

The AI generates a contextual representation of the recording.

**Stage 8: Structured Output Validation**

The application validates the returned JSON using the defined schemas.

**Stage 9: Graph Construction**

The graph builder creates nodes and edges.

**Stage 10: Database Persistence**

The extracted information is stored using SQLAlchemy.

**Stage 11: Frontend Visualization**

The frontend retrieves and displays the processed results.

### Expected Semantic JSON Structure

```json
{
  "events": [
    {
      "name": "Door Opening",
      "description": "A door is opened.",
      "timestamp_start": 4.2,
      "timestamp_end": 6.8
    }
  ],
  "actions": [
    {
      "actor": "Person A",
      "verb": "opens",
      "object": "door",
      "event_ref": "event_001"
    }
  ],
  "temporal_relations": [
    {
      "from": "event_001",
      "to": "event_002",
      "type": "before"
    }
  ],
  "context": {
    "setting": "Indoor environment",
    "mood": "Conversational",
    "topic": "Daily activities",
    "summary": "A sequence of activities occurs inside a room."
  }
}
```

The application should validate event references, timestamps, relationship types, and required fields before persisting the response.

---

## 12. Graph Construction and Representation

The graph representation is designed to connect individual semantic entities into a meaningful structure.

### Example Graph

```text
                  AUDIO RECORDING
                         |
                         |
                    EVENT 001
                   Door Opening
                         |
                         |
                    ACTION 001
                   Opens Door
                         |
                         |
                    EVENT 002
                   Person Enters
                         |
                         |
                    ACTION 002
                    Enters Room
                         |
                         |
                    EVENT 003
                   Places Bag
                         |
                         |
                    CONTEXT
                 Indoor Environment
```

This is an illustrative representation. The actual graph structure is generated from extracted records and their relationships.

### Graph Node Categories

| Node Type | Description |
|---|---|
| Event | Represents an identified occurrence |
| Action | Represents an action performed |
| Context | Represents contextual information |

### Graph Edge Categories

| Edge Type | Description |
|---|---|
| BEFORE | One event precedes another |
| AFTER | One event follows another |
| DURING | One event overlaps another |
| PERFORMS | Actor performs an action |
| ASSOCIATED_WITH | Connects related entities |

Additional relationship types can be introduced as the graph model evolves.

### Graph Visualization

The frontend uses react-force-graph-2d to display nodes and links.

The visualization supports:

- Interactive graph exploration.
- Node selection.
- Relationship inspection.
- Zooming and panning.
- Graph filtering.
- Node details.
- Relationship labels.

---

## 13. Frontend Architecture

The frontend is developed using React, Vite, and Tailwind CSS.

It provides a responsive interface for uploading audio, viewing extracted events, exploring semantic relationships, and searching processed recordings.

### Main Application Pages

**Dashboard**

Displays application statistics, recent recordings, processing activity, and summary information.

**Upload Page**

Provides audio uploading, file selection, upload progress, and processing controls.

**Graph Page**

Displays the generated semantic event graph and its relationships.

**Events Page**

Displays extracted events through event cards, lists, and chronological timelines.

**Search Page**

Provides an interface for searching semantic information across audio recordings.

**Not Found Page**

Handles invalid frontend routes.

### Reusable Components

The application follows a component-based architecture.

Reusable components include:

- Navbar.
- Sidebar.
- Footer.
- AudioUploader.
- AudioPlayer.
- AudioCard.
- EventGraph.
- GraphControls.
- NodeDetails.
- EventTimeline.
- EventCard.
- ActionCard.
- ContextPanel.
- SemanticSearch.
- SearchResults.
- Toast.
- Modal.
- Spinner.

This architecture improves maintainability, code organization, and component reuse.

---

## 14. REST API Documentation

The backend exposes REST endpoints for audio management, processing, event retrieval, graph visualization, and semantic searching.

### Health Check

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check backend availability |

### Audio Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/audio/upload` | Upload an audio file |
| GET | `/api/audio` | Retrieve all audio records |
| GET | `/api/audio/{id}` | Retrieve audio details |
| DELETE | `/api/audio/{id}` | Delete an audio record |

### Audio Processing

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/process/{audio_id}` | Start audio processing |
| GET | `/api/process/{audio_id}/status` | Retrieve processing status |

### Event Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/events/{audio_id}` | Retrieve extracted events |
| GET | `/api/actions/{audio_id}` | Retrieve extracted actions |
| GET | `/api/temporal/{audio_id}` | Retrieve temporal relationships |
| GET | `/api/context/{audio_id}` | Retrieve contextual information |

### Graph Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/graph/{audio_id}` | Retrieve graph nodes and edges |

### Semantic Search

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/search` | Search semantic information |

These endpoints describe the planned API contract. Actual request and response schemas should be documented in the API implementation and Swagger documentation.

---

## 15. Installation and Setup

Follow these instructions to configure the development environment.

### Prerequisites

Install the following tools:

- Python 3.11 or compatible version.
- Node.js.
- npm.
- Git.
- Visual Studio Code.
- Google Gemini API key.

Optional:

- FFmpeg for audio conversion.
- Postman for API testing.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/audio-semantic-event-graph.git

cd audio-semantic-event-graph
```

### Step 2: Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use:

```cmd
venv\Scripts\activate.bat
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=sqlite:///./audio_semantic.db

UPLOAD_DIR=uploads

MAX_UPLOAD_SIZE=52428800

DEBUG=True
```

Replace the placeholder API key with your actual Gemini API key.

Never commit the real `.env` file to GitHub.

### Step 4: Initialize the Database

Run the database initialization process:

```bash
python -m app.db.init_db
```

This should create the configured SQLite tables.

### Step 5: Start the Backend

Run:

```bash
python run.py
```

Alternatively, if the FastAPI application exposes `app` from `app`:

```bash
uvicorn app:app --reload
```

Use the entry point matching your actual application configuration.

Backend development server:

```text
http://127.0.0.1:8000
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 6: Frontend Setup

Open another terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the frontend `.env` file:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the frontend development server:

```bash
npm run dev
```

Open the application in your browser using the URL displayed by Vite, normally:

```text
http://localhost:5173
```

---

## 16. Application Workflow

The complete application workflow is:

1. User opens the web application.
2. User navigates to the upload page.
3. User selects an audio recording.
4. Frontend sends the recording to the backend.
5. Backend validates the file.
6. Audio metadata is extracted and stored.
7. User initiates audio processing.
8. Gemini analyzes the audio or processed transcript.
9. Semantic events are extracted.
10. Actors and actions are identified.
11. Temporal relationships are analyzed.
12. Contextual information is generated.
13. Structured output is validated.
14. Graph nodes and edges are constructed.
15. Results are stored in SQLite.
16. Frontend retrieves the generated information.
17. User explores events and graph relationships.
18. User performs semantic searches.

---

## 17. Error Handling and Validation

Reliable processing requires proper handling of invalid files, API failures, malformed responses, and database errors.

The application should handle:

- Unsupported audio formats.
- Empty file uploads.
- Oversized files.
- Missing API credentials.
- Gemini API failures.
- API rate limits.
- Network timeouts.
- Invalid JSON responses.
- Missing semantic fields.
- Invalid event references.
- Database connection failures.
- Missing audio records.
- Invalid graph relationships.

### Recommended Processing States

```text
UPLOADED
   |
   v
PENDING
   |
   v
PROCESSING
   |
   +----------------+
   |                |
   v                v
COMPLETED         FAILED
```

Processing status should be stored in the database so users can understand the current state of each recording.

---

## 18. Testing Strategy

The project includes a backend testing structure.

### Audio Route Tests

`test_audio_routes.py`

Tests should cover:

- Audio upload.
- File validation.
- Audio retrieval.
- Invalid file handling.
- Audio deletion.

### Semantic Service Tests

`test_semantic_service.py`

Tests should cover:

- Gemini response handling.
- Structured output validation.
- Missing fields.
- Invalid JSON.
- API error handling.

External Gemini calls should be mocked during unit testing where appropriate.

### Graph Builder Tests

`test_graph_builder.py`

Tests should cover:

- Event node creation.
- Action node creation.
- Context node creation.
- Edge generation.
- Relationship validation.
- Invalid references.

### Manual Testing

Use Swagger UI or Postman to test backend endpoints.

Perform complete integration testing using the following workflow:

```text
Upload Audio
     |
     v
Start Processing
     |
     v
Verify Extracted Events
     |
     v
Verify Actions
     |
     v
Verify Temporal Relations
     |
     v
Verify Context
     |
     v
Verify Graph
     |
     v
Test Semantic Search
```

---

## 19. Performance and Resource Considerations

The application is designed to avoid unnecessary local GPU requirements.

### Performance Considerations

- Delegate intensive AI analysis to Gemini.
- Avoid repeatedly uploading the same audio.
- Validate files before API requests.
- Store processing results for later retrieval.
- Avoid unnecessary database queries.
- Use pagination for large event collections.
- Limit graph visualization to relevant nodes.
- Handle API timeouts and retries carefully.
- Use background processing when longer operations are required.

### Scalability Considerations

The initial implementation uses SQLite and local file storage.

For larger deployments, the architecture can be extended with:

- PostgreSQL.
- Redis.
- Celery or another task queue.
- Cloud object storage.
- Dedicated vector databases.
- Containerized deployment.
- Authentication and authorization.

These are future architectural possibilities rather than requirements for the initial practice implementation.

---

## 20. Security Considerations

Security is important because audio recordings and API credentials may contain sensitive information.

Recommended practices:

1. Store API credentials in environment variables.
2. Exclude `.env` files from version control.
3. Validate uploaded file types.
4. Restrict upload sizes.
5. Generate safe server-side filenames.
6. Avoid exposing local filesystem paths.
7. Validate all incoming API requests.
8. Handle external API errors safely.
9. Avoid logging API keys or sensitive audio content.
10. Configure CORS with appropriate allowed origins.
11. Implement authentication before multi-user deployment.
12. Define an appropriate audio retention and deletion policy.

Users should upload only audio they have permission to process.

---

## 21. Project Development Roadmap

The project can be implemented through the following development phases.

### Phase 1: Environment and Project Setup

- Create the project directory.
- Configure the backend environment.
- Configure the React frontend.
- Install dependencies.
- Configure Gemini API credentials.
- Create the initial folder structure.

### Phase 2: Database Development

- Create SQLAlchemy models.
- Configure SQLite.
- Define database relationships.
- Implement database initialization.
- Test database operations.

### Phase 3: Backend Development

- Implement audio upload.
- Implement audio validation.
- Implement audio storage.
- Integrate Gemini API.
- Develop semantic extraction.
- Implement temporal analysis.
- Implement graph construction.
- Develop REST endpoints.

### Phase 4: Backend Testing

- Test upload endpoints.
- Test AI integration.
- Test semantic JSON responses.
- Test graph generation.
- Validate database persistence.

### Phase 5: Frontend Development

- Develop application layout.
- Build the dashboard.
- Implement audio uploading.
- Build audio playback components.
- Develop event visualization.
- Implement graph visualization.
- Develop semantic search.

### Phase 6: Full-Stack Integration

- Connect React with FastAPI.
- Configure Axios.
- Implement processing states.
- Handle API errors.
- Verify frontend/backend communication.

### Phase 7: Testing and Refinement

- Perform end-to-end testing.
- Improve graph visualization.
- Refine UI responsiveness.
- Optimize database queries.
- Improve error handling.
- Validate semantic output.

### Phase 8: Documentation and Deployment Preparation

- Complete README documentation.
- Document API endpoints.
- Add architecture documentation.
- Capture application screenshots.
- Prepare demonstration audio samples.
- Create a project demonstration video.
- Push the completed project to GitHub.

---

## 22. Project Scope and Limitations

The initial implementation focuses on a lightweight, practical audio intelligence application.

The following are outside the required initial scope:

- Kubernetes orchestration.
- Distributed microservices.
- Multi-user authentication.
- Complex role-based authorization.
- Redis-based distributed processing.
- Large-scale cloud infrastructure.
- Enterprise monitoring systems.
- Dedicated GPU infrastructure.

### Current Technical Limitations

The quality of semantic extraction depends on:

- Audio quality.
- Background noise.
- Gemini model capabilities.
- API response quality.
- Timestamp availability.
- Prompt design.
- Structured output validation.

AI-generated event descriptions and temporal relationships may contain inaccuracies.

A semantic interpretation should not automatically be considered verified ground truth.

The application should preserve uncertainty and avoid presenting inferred information as directly observed fact.

---

## 23. Future Enhancements

The architecture provides opportunities for additional development.

### 23.1 Advanced Temporal Reasoning

Introduce more sophisticated temporal relationship analysis, including overlapping events, nested events, and complex activity sequences.

### 23.2 Causal Relationship Extraction

Extend the graph model to represent possible causal relationships between events.

Causal interpretations should be distinguished from simple temporal ordering.

### 23.3 Speaker Identification

Introduce speaker diarization to distinguish different speakers in conversational recordings.

### 23.4 Audio Event Classification

Add specialized audio classification for environmental sounds and non-speech events.

### 23.5 Vector-Based Semantic Search

Integrate embedding models and a vector database to support semantic retrieval across large audio collections.

### 23.6 Multi-Recording Knowledge Graph

Connect related events across multiple recordings to create a larger semantic knowledge graph.

### 23.7 Advanced Graph Analytics

Introduce:

- Relationship discovery.
- Graph filtering.
- Connected-component analysis.
- Event clustering.
- Temporal graph exploration.
- Entity relationship analysis.

### 23.8 Export and Reporting

Allow users to export extracted semantic information in:

- JSON.
- CSV.
- PDF.
- Graph-compatible formats.

### 23.9 Advanced AI Reasoning

Introduce an additional reasoning layer capable of answering questions using extracted events, actions, temporal relationships, and contextual information.

### 23.10 Cloud Deployment

Deploy the platform using cloud infrastructure with secure file storage, scalable backend processing, and managed database services.

---

## 24. Interview Discussion Points

This project demonstrates several important engineering concepts.

### AI and Machine Learning

- Multimodal AI integration.
- Prompt engineering.
- Structured AI outputs.
- Semantic information extraction.
- Contextual understanding.
- AI response validation.

### Backend Engineering

- REST API development.
- FastAPI application architecture.
- SQLAlchemy ORM.
- Database relationship management.
- File upload handling.
- Service-oriented code organization.

### Frontend Engineering

- React component architecture.
- API integration.
- State management.
- Interactive data visualization.
- Responsive interface development.

### Data Engineering

- Structured information extraction.
- Entity relationships.
- Temporal data modeling.
- Graph representation.
- Data persistence.

### System Design

- Modular architecture.
- Processing pipelines.
- Separation of concerns.
- External API integration.
- Error handling.
- CPU-efficient development.

### Important Interview Question

**What makes this project different from a conventional speech-to-text application?**

A conventional speech-to-text application primarily converts spoken audio into textual information.

Audio Semantic Event Graph goes further by transforming audio information into structured semantic representations.

It identifies events, actors, actions, temporal relationships, and contextual information, and connects these entities through a semantic graph.

This enables users to explore not only what was said, but also how identified activities and events relate to each other.

---

## 25. Repository Information

**Project Name:** Audio Semantic Event Graph

**Repository:** [audio-semantic-event-graph](https://github.com/vishakha2121/audio-semantic-event-graph)

**Repository Owner:** [vishakha2121](https://github.com/vishakha2121)

**Primary Language:** Python and JavaScript

**Backend:** FastAPI

**Frontend:** React + Vite

**Database:** SQLite

**AI Integration:** Google Gemini API

**Project Category:** Generative AI / Multimodal AI / Semantic Graph Processing

---

## 26. Conclusion

Audio Semantic Event Graph explores an important direction in artificial intelligence: transforming unstructured audio into meaningful, structured, and interconnected knowledge.

Rather than treating audio as a simple source of textual information, the system aims to understand the semantic content behind recordings.

By combining multimodal AI, semantic event extraction, action identification, temporal relationship analysis, contextual understanding, graph construction, and interactive visualization, the project establishes a foundation for more advanced audio intelligence applications.

Its modular architecture separates audio processing, AI integration, semantic analysis, graph generation, database persistence, and frontend visualization.

The use of Google's Gemini API makes the initial implementation practical for CPU-only development environments, while FastAPI, React, and SQLite provide a lightweight full-stack foundation.

The project can serve as a foundation for future research and development in:

- Audio intelligence.
- Multimodal AI.
- Semantic event understanding.
- Temporal reasoning.
- Knowledge graph generation.
- AI-powered information retrieval.
- Context-aware intelligent systems.

**The central vision is simple: transform audio from an unstructured recording into an interconnected representation of meaningful events, actions, and context.**

---

## 27. License

This project can be distributed under the MIT License.

Add a `LICENSE` file containing the appropriate MIT License text before describing the repository as officially licensed under MIT.

---

<p align="center">

**Audio Semantic Event Graph**

*From Audio Signals to Semantic Intelligence.*

Built with Python, FastAPI, React, SQLite, and Google Gemini API.

</p>