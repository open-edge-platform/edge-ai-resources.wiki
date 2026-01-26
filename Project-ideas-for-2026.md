### 1. Web-Based AI-Assisted OS Image Builder for Intel Edge AI Suites

**Short description:**
Deploying Intel Edge AI Suites (Metro AI, Manufacturing AI, Retail AI, Robotics AI) requires users to manually configure OS images with correct drivers, dependencies, and optimizations—a multi-step process involving kernel setup, GPU/NPU driver installation, and OpenVINO configuration. This project creates a web interface for OS Image Composer that dramatically simplifies this workflow through AI-powered natural language interaction. Users describe their target workload (e.g., "smart intersection with sensor fusion" or "defect detection for manufacturing") and receive a production-ready OS image template with all required packages pre-configured. The interface features conversational template refinement using Template-Enriched RAG, visual YAML editing with real-time validation, and build progress monitoring. By abstracting the complexity of edge image configuration, this project accelerates developers' path from Edge AI Suite selection to deployment-ready custom OS images (image templates).

**Expected outcomes:**
* Web application enabling visual creation of edge OS images for OEP-supported distributions 
* AI Chat interface for natural language template generation aligned with edge use cases (IoT, AI/ML inference, industrial automation) 
* Visual template editor with validation against OEP best practices 
* Build dashboard with progress monitoring and log viewing 
* Template library organized by OEP deployment scenarios (edge gateway, inference node, minimal sensor, etc.) 
* Session persistence for iterative template refinement 
* **Stretch goal:** Docker-based deployment packaging 

**Skills required/preferred:**
* Required: Go programming, React or Vue.js, REST API design, HTML/CSS, Git 
* Preferred: WebSocket, YAML/JSON validation, Docker, familiarity with edge computing concepts, understanding of RAG systems 

**Mentors:**
[Alpesh Rodage](https://github.com/arodage), [Mats Agerstam](https://github.com/magerstam)

**Size of project:**
350 hours

**Difficulty:**
Medium