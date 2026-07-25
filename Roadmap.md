# Phase 1 — AI & GenAI Basics

Teach:

- AI vs ML vs Deep Learning vs GenAI
- Generative AI concepts
- LLM basics
- Tokens
- Context window
- Parameters
- Training vs inference
- Transformer architecture — high level

Practical:
```
Use ChatGPT/Gemini/Claude
Compare good vs bad prompts
Generate text, code, JSON
Ask AI to summarize documents
```
Mini Project:
```
👉 AI Prompt Playground
```

# Phase 2 — Python for GenAI

Teach only the Python needed for AI development

- Variables & data types
- Lists, tuples, dictionaries
- Functions
- Classes
- Exception handling
- File handling
- JSON
- Virtual environment
- pip
- API calls
- requests
- Practical:
```
    Python
        ↓
    Call LLM API
        ↓
    Send Prompt
        ↓
    Receive Response
        ↓
    Display Result
```

# Phase 3 — Prompt Engineering

Teach:

- Zero-shot prompting
- Few-shot prompting
- Role prompting
- Instruction prompting
- Context
- Constraints
- Output formatting
- JSON output
- Structured prompts
- Chain-of-thought concepts
- Prompt templates
- Practical exercises:
```
    Resume generator
    SQL query generator
    Email generator
    Code generator
    Text summarizer
    JSON extractor

    Mini Project:
        👉 AI Resume Analyzer
```
# Phase 4 — LLM API Integration
Teach students how applications communicate with LLMs.
```
    Frontend
        ↓
    Backend API
        ↓
    LLM API
        ↓
    Model
        ↓
    Response
        ↓
    Frontend
```

Teach:

- API keys
- Environment variables
- REST API
- Request/Response
- System prompt
- User prompt
- Temperature
- Max tokens
- Streaming responses

# Phase 5 — Embeddings & Vector Databases

This is a very important practical concept.

Teach:

- What are embeddings?
- Text → Vector
- Semantic similarity
- Vector search
- Chunking
- Metadata
- Vector databases

Popular tools:
```
FAISS
ChromaDB
Pinecone
Weaviate
```
Practical Project: 👉 Semantic Search Application
```
Example:

Student asks:
"What is the leave policy?"

Documents
     ↓
Chunking
     ↓
Embeddings
     ↓
Vector Database
     ↓
Similarity Search
     ↓
Relevant Content
```
# Phase 6 — RAG ⭐

This should be one of your main practical modules.

RAG = Retrieval-Augmented Generation

```
PDF / Documents
       ↓
Text Extraction
       ↓
   Chunking
       ↓
   Embedding
       ↓
   Vector DB
       ↓
  User Question
       ↓
Similarity Search
       ↓
Relevant Context
       ↓
      LLM
       ↓
    Answer
```

Projects:
```
📄 PDF Chatbot
🏫 College Knowledge Chatbot
🏢 Company Policy Chatbot
📚 Course Material Chatbot
```
Best classroom project:
```
👉 Chat with Your PDF
```

# Phase 7 — LangChain / LlamaIndex

After students understand the fundamentals, introduce frameworks.

LangChain:

- Prompt Templates
- Models
- Output Parsers
- Chains
- Retrievers
- RAG
- Memory
- Tools
- Agents

LlamaIndex:

- Document ingestion
- Indexing
- Retrieval
- RAG

Project:
👉 College AI Assistant

# Phase 8 — AI Agents ⭐ Advanced

```
User
 ↓
AI Agent
 ↓
Reasoning / Planning
 ↓
Tool Selection
 ↓
Tool Execution
 ↓
Result
 ↓
Final Answer
```
Teach concepts:

- Agent
- Tools
- Function calling
- Tool calling
- Memory
- Planning
- Multi-step workflows
Practical Project:

- 👉 AI Travel Assistant

```
User:
"Plan my Chennai trip"

AI Agent
   ├── Weather Tool
   ├── Maps Tool
   ├── Restaurant Tool
   └── Hotel Tool
          ↓
     Final Itinerary

```

# Phase 9 — Multimodal GenAI

Teach:

- Text → Text
- Text → Image
- Image → Text
- Audio → Text
- Text → Audio
- Video understanding

Projects:

- Image Analyzer
- OCR Application
- Voice AI Assistant
- AI Meeting Summarizer
- Image Caption Generator

Phase 10 — Production GenAI

Teach students how to build real applications.

FastAPI / Flask
React
Authentication
Database
API security
Rate limiting
Logging
Caching
Prompt management
Cost optimization
Model selection
Evaluation
Monitoring