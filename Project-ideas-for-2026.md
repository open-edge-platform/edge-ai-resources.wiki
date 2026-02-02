### 1. AVX2-Accelerated Collision Detection for Real-Time MPC in Humanoid Robotics

**Short description:**
In complex robotics tasks like humanoid mobile manipulation, real-time collision detection is the primary computational bottleneck for Model Predictive Control (MPC). The OCS2 (Optimal Control for Switched Systems) library currently relies on scalar computations that do not fully leverage modern CPU architectures. In this task, we will implement AVX2 SIMD (Single Instruction, Multiple Data) acceleration for the collision detection pipeline within OCS2. By vectorizing distance queries and primitive-based checks (e.g., sphere-to-capsule or box-to-box), we aim to achieve a significant speedup in the control loop. This optimization will allow humanoid platforms to compute safer, more fluid trajectories in cluttered environments with lower latency.

**Expected outcomes:**
A high-performance collision detection module integrated into OCS2 using AVX2 intrinsic, showing measurable reduction in MPC solve times for humanoid manipulation.

**Skills required/preferred:**
Advanced C++, familiarity with AVX2 SIMD intrinsic, understanding of collision detection algorithms (e.g., GJK, SAT), and basic knowledge of Model Predictive Control (MPC).

**Mentors:**
[Xian Wu](https://github.com/xwu2intel)

**Size of project:**
350 hours

**Difficulty:**
Medium to hard

### 2. Optimize a VLA model for embodied intelligence

**Short description:**
The goal of this project is to optimize Vision-Language-Action (VLA) models, which are designed for robotic control, e.g. GR00T, PI0.5, etc, to achieve high-performance, real-time inference on Intel integrated Graphics Processing Units (iGPUs) . This involves a deep technical dive into the full inference pipeline, with a focus on Intel's OpenVINO toolkit and the oneAPI Deep Neural Network Library (oneDNN), even the hardware-specific features. The outcome is clearly to speedup the deployment of embodied intelligence systems on Intel Architecture (IA).

**Expected outcomes:**
By optimizing a specific VLA model on Intel iGPU, figure out the bottle neck of AI enabling on IA, implement optimized kernels, and summarize the methodology for the portability of optimizations.

**Skills required/preferred:**
Understanding of graphics pipelines (GPU programming is a plus), DL basics, robotics

**Mentors:**
Na Cui

**Size of project:**
350 hours

**Difficulty:**
Medium to hard

### 3. Visualizing Intel Hardware Utilization for Edge AI Workloads

**Short description:**
Efficient edge deployment on Intel architecture requires deep insight into hardware utilization to correlate edge AI workload behavior with system performance metrics (CPU/GPU/NPU/IPUs, memory, power, etc.). This project will create a web-based dashboard using React that visualizes real-time and post-hoc performance telemetry from Intel hardware during AI workloads tests. The solution will allow practitioners, researchers, and developers to intuitively explore performance data, spot hardware bottlenecks, and make informed optimization decisions — all with a modern UI grounded in live graphs, heatmaps, and interactive timelines. A dedicated UI will:

* Showcase Intel HW capabilities for OEMs/ODMs/ISVs during events & presentations
* Boost accessibility of performance data for non-expert users and domain specialists
* Facilitate comparisons across runs, models, and configuration settings

This aligns with the Open Edge Platform ecosystem’s goal of simplifying workload optimization and performance insights across Intel architectures.

**Expected outcomes:**
* A survey of existing visualization techniques for HW utilization
* Design & implement a responsive UI using React to present performance metrics from Intel CPUs/GPUs/NPUs/IPUs during Edge AI workload testing
* Integrate real-time data visualization for key hardware performance counters (utilization %, clock speed, memory throughput, temperature, power draw)

**Skills required/preferred:**
* Required: React, TypeScript, REST/Socket APIs, UI design fundamentals, keen eye for design and aesthetics
* Preferred: Familiarity with performance counters and telemetry, basic knowledge of benchmarking workflows, UI data visualization libraries (e.g., D3, Recharts)
* Bonus: Understanding of hardware profiling metrics

**Mentors:**
[Wiktoria Kalisz](https://github.com/KaliszWiktoria), [Pawel Zak](https://github.com/p-zak), [Jacek Jankowski](https://github.com/grey-eminence)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 4. Scenescape tracking function optimization for ultra high density scenes

**Short description:**
Intel SceneScape as an Open Edge Platform component, makes writing applications based on sensor data faster, easier and better by reaching beyond vision-based AI to realize spatial awareness through contextualization of multimodal sensor data in a common reference frame. It provides a collection of microservices, tools and supporting containers to quickly move from single sensor analytics to a multimodal aggregated scene view. The challenge is to implement fluent object tracking and analytics without lost tracks in ultra high density scenes.

This aligns with the Open Edge Platform ecosystem’s goal of enabling workload optimization and performance insights across Intel architectures.

**Expected outcomes:**
* Implement new tracking micro-service for 1000+ objects tracking on one scene without lost tracks in multi-camera environment
* Integrate new micro-service with Scenescape solution on github CI/CD
* Enable tests and perform full validation cycle to prove quality of the delivered micro-service and full Scenescape solution

**Skills required/preferred:**
* Required: REST/Socket APIs, C/C++ & Python
* Preferred: Familiarity with performance counters and telemetry, basic knowledge of benchmarking workflows
* Bonus: Understanding of hardware profiling metrics

**Mentors:**
[Tomasz Dorau](https://github.com/tdorauintc), [Lukasz Talarczyk](https://github.com/ltalarcz)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 5. Web-Based AI-Assisted OS Image Builder for Intel Edge AI Suites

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

### 6. System Migration Tool for Enterprise Linux

**Short description:**
Developers building Edge AI solutions often prototype on Edge Microvisor Toolkit (EMT) then need to deploy to production environments running enterprise Linux distributions (RHEL, SUSE, CentOS, Fedora). Today, recreating an EMT environment on a different RPM-based OS requires manually tracking packages, exporting Docker containers, and reconfiguring system settings, a tedious and error-prone process. This project creates a CLI tool that captures a complete EMT system setup and generates portable migration scripts for target distributions. The tool analyzes installed packages, Docker images, and configurations, then produces re-runnable scripts with cross-distro package mapping and recovery logic. By automating the "works on EMT, deploy anywhere" workflow, this project enables ISVs and solution builders to develop Edge AI Suites on EMT and confidently deploy to their customers' diverse infrastructure.

**Expected outcomes:**
* CLI tool that captures EMT system state (packages, Docker images, configurations)
* Cross-distribution package mapping for RHEL, SUSE, CentOS, Fedora
* Generated shell scripts for reproducible deployment on target systems
* Docker image export/import automation
* Incremental update and validation capabilities
* Error recovery with resume-from-failure support

**Skills required/preferred:**
Go programming, RPM package management, shell scripting, Docker, Linux system administration

**Mentors:**
[Yock Gen Mah](https://github.com/yockgen), [Lishan Liu](https://github.com/liulis-sg)

**Size of project:**
350 hours 

**Difficulty:**
Medium

### 7. AI-Powered Diagnostic Agent for edge devices

**Short description:**
When Edge AI deployments fail in the field, developers face a challenging debugging process—manually sifting through kernel logs, hardware diagnostics, and system journals to identify root causes. This project creates a command-line diagnostic agent for Edge Microvisor Toolkit (EMT) that brings AI-assisted troubleshooting directly to the edge device. The agent collects system, kernel, and hardware logs locally and uses on-device LLMs to provide log summarization, natural language Q&A, and root cause analysis—all without sending sensitive data off the device. By integrating with a knowledge base of known issues and solutions, the tool can match symptoms to documented fixes and suggest actionable remediation steps. The extensible architecture allows teams to add custom diagnostic checks and connect to issue trackers like GitHub Issues, building institutional knowledge over time.

**Expected outcomes:**
* CLI diagnostic agent running natively on EMT
* Automated log collection and analysis (system, kernel, hardware)
* On-device LLM-powered summarization, Q&A, and root cause recommendations
* Knowledge base integration for matching issues to known solutions
* Plugin architecture for custom diagnostic checks and swappable AI models
* Issue tracker integration (e.g., GitHub Issues) for knowledge capture

**Skills required/preferred:**
Python, Linux system debugging, LLM experience (Llama, DistilBERT), LangChain framework

**Mentors:** 
[Lishan Liu](https://github.com/liulis-sg), Peng Andy

**Size of project:** 
350 hours

**Difficulty:** 
Medium

### 8. Auto-Labeling "Data Factory" & Edge Training Integration 

**Short description:**
Our prompt framework (under development, soon to be open sourced) currently excels at allowing users to detect objects instantly using Zero-Shot foundation models. However, while these models are powerful, they can be computationally expensive for large-scale, 24/7 deployment on resource-constrained edge hardware. Conversely, efficient supervised models (like YOLO or MobileNet) are perfect for the edge but require thousands of labeled images and weeks of manual effort to train. 

This project will introduce a "Cold Start" Data Factory capability to the framework. This new feature allows users to leverage the powerful zero-shot capabilities of our prompt framework not just for live inference, but as a "Teacher" to automatically generate high-quality labeled datasets for efficient "Student" models. 

By adding this capability, our Prompt framework will become a critical upstream tool that feeds into mature training ecosystems. The contributor will implement a workflow where users can: 
1. Define a task using visual/text prompts on a few frames.   
2. Run an automated "batch inference" job over video streams/files to generate robust pseudo-labels (auto-annotation).   
3. Export these labeled datasets into industry-standard formats (YOLO, COCO, CVAT) for external use.   
4. Integrate directly with OTX to fine-tune lightweight models on the generated data. 

**Expected outcomes:**
* Datumaro Integration: Integration of the Datumaro library into the application backend dependencies.   
* DatasetWriter Component: Implementation of a new `StreamWriter` in the pipeline that buffers frames and model predictions, converting them into Datumaro objects.   
* Format Support: Capabilities to serialize the buffer into standard formats (YOLO, COCO, etc.) using Datumaro’s native exporters.   
* UI Integration: A "Record/Export" control in the frontend to start/stop data capture and select the desired output format. 

**Skills required/preferred:**
* Python and backend application development
* Familiarity with deep learning workflows and model training using PyTorch
* Experience with dataset formats such as YOLO and COCO 
* Understanding of video processing and batch inference pipelines
* Experience with or interest in Datumaro, OTX, or similar ML tooling ecosystems
* (Nice to have) Frontend–backend integration experience (for UI control wiring)

**Mentors:**
[Mikhail Pryakhin](https://github.com/mpryahin), [Eugene Liu](https://github.com/eugene123tw)

**Size of project:**
350 hours 

**Difficulty:**
Hard

### 9. Synthetic Anomaly Generation

**Short description:**
Most unsupervised anomaly detection models (like PatchCore or Padim) are trained only on "normal" data. However, determining the anomaly threshold typically requires a labeled validation set containing both normal and anomalous images. This project aims to implement and benchmark a suite of State-of-the-Art (SOTA) Synthetic Anomaly Generation techniques within the `anomalib` framework. The goal is to create realistic, out-of-distribution samples that allow the model to automatically calibrate its decision threshold during the validation split, ensuring high performance in real-world deployments without requiring manual labeling.

**Expected outcomes:**
1. Literature Survey:
Perform a comprehensive survey of synthetic anomaly methods, categorizing such as (left to the students):
    * Heuristic/Procedural: Perlin noise (current Anomalib default), Fractal noise, etc.
    * Feature-based: DRAEM (Discriminative Reconstruction), CutPaste, and MemSeg.
    * Generative: Diffusion-based (AnomalyDiffusion) and GAN-based synthesis.
2. Report:
The student should deliver a detailed report on this study.
3. Benchmarking Performance and Efficiency:
Compare generation speed across PyTorch and OpenVINO. The solution should focus on resource economy and ideally run on CPU.
4. Implementation:
    * The best method from the study should be integrated into Anomalib. For example: an "on-the-fly" augmentation pipeline where synthetic anomalies are generated during the `val_dataloader` loop, avoiding the need for temporary disk storage.
    * Focus on methods that capture "local" nature (scratches, holes, stains) rather than global style shifts.

**Skills required/preferred:**
* Deep Learning Frameworks: Proficiency in PyTorch, PyTorch Lightning, generative models (GANs/Diffusion).
* Deployment: Basic understanding of OpenVINO for inference optimization.
* Computer Vision: Experience with image processing (OpenCV, Albumentations).
* Research Experience: Ability to read, implement, and benchmark academic papers.

**Mentors:**
[Ashwin Vaidya](https://github.com/ashwinvaidya17), [Rajesh Gangireddy](https://github.com/rajeshgangireddy)

**Size of project:**
350 hours 

**Difficulty:**
Medium

### 10. Multi-Camera Support for Anomalib

**Short description:**
Industrial anomaly detection often requires monitoring an object from multiple angles (e.g., top, side, and bottom views) simultaneously. This project aims to extend our application based on Anomalib to support multi-camera streams. The student will develop the infrastructure to either:
1. Orchestrate parallel pipelines: Training and running inference on individual models per camera view.
or
2. Multimodal/Multi-view fusion: Stacking or concatenating images from different cameras and process by a single, unified anomaly detection model. 

The project involves extending the React-based frontend, the FastAPI backend, and contributing new pipeline logic to the Anomalib library.

Useful Resources:
* https://github.com/open-edge-platform/anomalib/tree/main/src/anomalib/pipelines/tiled_ensemble
* https://anomalib.readthedocs.io/en/latest/markdown/guides/reference/pipelines/index.html

**Expected outcomes:**
* UI Extensions: A multi-pane dashboard in Anomalib's application frontend using React and TanStack Query, etc. to manage configuration, live-view, and results for cameras.
* Backend Support: Update FastAPI endpoints to handle multi-camera registration, state management, and asynchronous processing of multiple streams.
* Anomalib Multi-Camera Pipeline: A new pipeline in Anomalib (similar to tiled_ensemble) that can aggregate results from multiple views or process a stacked input tensor.

**Skills required/preferred:**
* Frontend Development: Proficiency in React and TanStack Query for state management and UI components.
* Backend Development: Strong experience with FastAPI and asynchronous Python.
* Deep Learning: Understanding of CNNs and Transformers (e.g., how to modify input layers for stacked images or use ensemble methods).
* Anomalib Architecture: Familiarity with Anomalib's pipeline structure and the tiled_ensemble logic.

**Mentors:**
[Mark S Redeman](https://github.com/MarkRedeman), [Ashwin Vaidya](https://github.com/ashwinvaidya17) 

**Size of project:**
350 hours

**Difficulty:**
Medium

### 11. Multi-Camera Support for OTX

**Short description:**
Industrial setup involves monitoring an object from multiple angles (e.g., top, side, and bottom views) simultaneously. This project aims to extend our application based on OpenVINO Training Extensions (OTX) to support multi-camera streams. The student will develop the infrastructure to either:
1. Orchestrate parallel pipelines: Training and running inference on individual models per camera view.
Or
2. Multimodal/Multi-view fusion: Stacking or concatenating images from different cameras and process by a single, unified anomaly detection model. 

The project involves extending the React-based frontend, the FastAPI backend, and contributing new pipeline logic to the OpenVINO Training Extension library.

**Expected outcomes:**
* UI Extensions: A multi-pane dashboard in OTX’s application using React and TanStack Query, etc. to manage configuration, live-view, and results for cameras.
* Backend Support: Update FastAPI endpoints to handle multi-camera registration, state management, and asynchronous processing of multiple streams.
* Multi-Camera Pipeline: A new pipeline that can aggregate results from multiple views or process a stacked input tensor.

**Skills required/preferred:**
* Frontend Development: Proficiency in React and TanStack Query for state management and UI components.
* Backend Development: Strong experience with FastAPI and asynchronous Python.
* Deep Learning: Understanding of CNNs and Transformers (e.g., how to modify input layers for stacked images or use ensemble methods).

**Mentors:**
[Leonardo Lai](https://github.com/leoll2), [Kirill Prokofiev](https://github.com/kprokofi)

**Size of project:**
350 hours 

**Difficulty:**
Medium

### 12. leRobot policies integration into our new Robotics Framework

**Short description:**
The goal of the project is to add a compatibility layer that allows users to utilize policies from leRobot through our new Robotics framework interface. Policies wrapper with that layer should work as original Robotics Framework policies in most of the usecases (training, validation, inference) while being fully compatible with the original leRobot framework: leRobot users should be able to load and use them alongside with the original leRobot models.

**Expected outcomes:**
* A policy from leRobot can be trained via Robotics framework library
* Evaluation and benchmarking in Robotics Framework work for policies from leRobot
* A leRobot policy can be exported to a checkpoint compatible with the Robotics framework’s inference module.

**Skills required/preferred:**
* Python & Deep Learning: Strong experience with PyTorch and deep learning for computer vision and robotics.
* Frameworks: Familiarity with leRobot framework.

**Mentors:**
[Vladislav Sovrasov](https://github.com/sovrasov), [Samet Akcay](https://github.com/samet-akcay)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 13. Intelligent data collection for imitation learning for our new Robotics Framework

**Short description:**
This project aims to bring intelligent features to our Robotics Framework data collection process. Imitation learning assumes dataset for training consists of multiple episodes, and each of them demonstrates a successful solution for the task being solved. User collecting the dataset needs guidance to prevent learning on poorly recorded episodes. The goal is to provide that guidance and extra metrics which could help decide if there’s enough data to train on.

**Expected outcomes:**
* Implemented approach allows the Robotics Framework to detect common mistakes arising during data capturing via teleoperation and to filter out defective dataset samples.
* Add extended datasets statistics that directly or indirectly describe dataset quality and diversity.

**Skills required/preferred:**
* Python & Deep Learning: Strong experience with PyTorch and deep learning for computer vision and robotics.
* Frameworks: Familiarity with leRobot or other imitation learning frameworks.

**Mentors:**
[Arend Jan Kramer](https://github.com/ArendJanKramer), [Vladislav Sovrasov](https://github.com/sovrasov), [Samet Akcay](https://github.com/samet-akcay)

**Size of project:**
350 hours

**Difficulty:**
Hard

### 14. Object Detection Tracking Support for OTX

**Short description:**
Many real-world deployment scenarios require object detection with stable identities over time, commonly referred to as Multi-Object Tracking (MOT). Typical use cases include counting items on conveyor belts, monitoring moving assets, measuring dwell time within specific zones, and enabling reliable downstream logic that depends on consistent object IDs rather than frame-by-frame detections.
This project introduces Multi-Object Tracking (MOT) capabilities into the OTX library with the following goals:
* Seamlessly integrate with OTX’s design philosophy and align with existing object detection workflows, including APIs, configuration files, entities, and inference patterns.
* Support OTX detection models (e.g., DETR-based, YOLO-based, and other OTX-supported detectors), treating tracking as a post-processing step applied to per-frame detection outputs.
* Deliver a working proof-of-concept, including a comparison of well-established tracking algorithms in realistic scenarios.

As part of the project, the student will implement and integrate a baseline MOT solution (such as ByteTrack or OC-SORT) and explore more advanced, SAM-2-inspired tracking concepts, including:
* Decoupled detector–tracker design: the detector processes each frame independently, while the tracker is responsible for maintaining consistent object identities across frames.
* Memory-based tracking mechanisms: maintaining a memory bank of object appearance features from previous frames to improve identity stability under occlusions and appearance variations.

**Expected outcomes:**
* OTX Tracking API: a supported tracking component integrated into OTX’s detection workflows, producing per-frame results with consistent `track_id` values.
* Unified output format: a stable schema containing `frame_id`, `track_id`, `bbox`, `score`, `label`, plus optional track metadata (age, velocity, state).
* Configurable tracking behavior: expose key knobs (association thresholds, track lifecycle, confidence gating, optional appearance/memory settings) consistent with OTX config patterns.
* PoC and comparison report: evaluate multiple tracking baselines (e.g., ByteTrack / OC-SORT / BoT-SORT / DeepSORT-like) and a memory-bank variant inspired by SAM-2 concepts; document pros/cons and recommended defaults for OTX.
* Inference integration: enable running tracking on videos / image sequences via OTX CLI in a way consistent with existing detection inference commands.
* Tracking evaluation support: provide tooling to evaluate tracking quality on MOT-style annotations (e.g., IDF1, ID switches, MOTA where applicable) and document how to use it in OTX.
* Documentation: user docs covering how to run tracking, tune parameters, and understand limitations.

**Skills required/preferred:**
* Python: Intermediate to advanced Python programming skills. Comfortable working with scientific Python libraries (NumPy, pandas) and reading/understanding existing codebases.
* Computer Vision fundamentals: Understanding of object detection concepts (bounding boxes, IoU, confidence scores). Familiarity with tracking basics is helpful.
* PyTorch basics: Experience with PyTorch tensors, basic operations, and working with model outputs.
* Software engineering practices: Ability to write clean, documented code and basic unit tests. Willingness to learn from code reviews.
* Bonus: Prior exposure to tracking algorithms (ByteTrack, DeepSORT, SORT) or video processing.
* Bonus: Experience with deep learning frameworks or production ML systems.

**Mentors:**
[Kirill Prokofiev](https://github.com/kprokofi), [Leonardo Lai](https://github.com/leoll2)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 15. Agentic AI for Predictive Maintenance of Cognitive Cities Critical Infrastructure

**Short description:**
Smart cities are evolving into cognitive cities powered by agentic AI, where critical infrastructure can sense, learn, detect issues, and make autonomous decisions. This enables early failure detection and predictive maintenance, reducing maintenance costs and preventing service disruptions. 

Intel Metro AI Suite release 26.0 provides an agentic Predictive Maintenance Pipeline for cognitive cities critical infrastructure (e.g., bridges, utilities, solar panels), using LLMs and VLMs optimized with OpenVINO to support applications across cognitive city use cases.
This project aims to leverage this pipeline to build a sample application and validate it on Intel Core Ultra using open datasets.

**Expected outcomes:**
Agentic AI-driven application for Predictive Maintenance for Cognitive Cities Critical Infrastructure

**Skills required/preferred:**
Required: Agentic AI models, familiarity with development on Intel HW and integrated AI accelerators, familiarity with building AI applications using open-source SW components 

Preferred: Familiarity with Intel OpenVINO, and AI models optimization

**Mentors:**
[Hassnaa Moustafa](https://github.com/hmoustaf), Gopi Krishna, Anand Bodas

**Size of project:**
175 or 350 hours (based on students’ availability, scope can be tuned)

**Difficulty:**
Medium 

### 16. Digital Twin for Smart Buildings with Situational Awareness

**Short description:**
Digital twins for smart buildings are essential to cognitive cities, creating real time virtual replicas for buildings that enable continuous monitoring, predictive maintenance, energy optimization, and data sharing across city systems. This helps buildings operate more efficiently, detect issues earlier, and respond autonomously to changing conditions, making cognitive cities more resilient.

Intel Metro AI Suite release 26.0 provides a modular pipeline that enables live data streaming from buildings, scene analytics, and situational awareness using AI models optimized with OpenVINO.

This project aims to leverage this pipeline to build a sample application that addresses critical scenarios in smart buildings by using diverse AI models, and to validate it on Intel Core Ultra with open datasets.

**Expected outcomes:**
Digital Twin Sample Application for Smart Buildings with Visualization and Dashboard

**Skills required/preferred:**
Required: Media streaming, AI models, familiarity with development on Intel HW and integrated AI accelerators, familiarity with building AI applications using open-source SW components 

Preferred: Familiarity with Intel OpenVINO, Intel SceneScape, and AI models optimization

**Mentors:**
[Hassnaa Moustafa](https://github.com/hmoustaf), Rob Watts

**Size of project:**
175 or 350 hours (based on students’ availability, scope can be tuned)

**Difficulty:**
Medium 

### 17. Agentic GraphRAG

**Short description:**
A simple [chat-question-and-answer](https://github.com/open-edge-platform/edge-ai-libraries/tree/main/sample-applications/chat-question-and-answer) currently exists that relies on semantic similarity for information retrieval. This project aims to extend that application into an Agentic Retrieval-Augmented Generation (RAG) system using a Graph Vector Database, enabling relational reasoning in addition to semantic similarity.

Public datasets (for example, [GraphRAG benchmarking datasets](https://github.com/microsoft/graphrag-benchmarking-datasets) and [VIINA](https://github.com/zhukovyuri/VIINA)) will be used. The solution should employ popular agentic frameworks and a GraphDB of the participant’s choice, aligned with mentor guidance. The approach should support extensibility to multimodal use cases. Models used must not exceed 13B parameters.

**Expected outcomes:**
* Extension of the existing ChatQnA application to an Agentic GraphRAG solution
* Updated UI to support agentic workflows
* Expanded documentation covering implementation details and benchmark results (including accuracy)
* Deployable solution using Docker and Helm charts

**Skills required/preferred:**
* Deep Learning and Generative AI experience
* Familiarity with popular open-source GenAI frameworks
* Strong programming skills
* Docker and Kubernetes experience
* Experience on Intel platforms (Core Ultra preferred)
* UI development experience

**Mentors:**
[Pankaj Singh](https://github.com/14pankaj), [Raghavendra Bhat](https://github.com/bharagha)

**Size of project:**
175 hours

**Difficulty:**
Medium

### 18. User Feedback–Led Fine-Tuning of Agentic GraphRAG

**Short description:**
This project builds on the Agentic GraphRAG topic by introducing user feedback–driven fine-tuning using mechanisms such as Thumbs Up / Thumbs Down on generated responses.

Participants are free to choose one or more strategies, including:
* Prompt tuning
* Model fine-tuning
* Knowledge graph updates
* Embedding alignment
All implementations must be based on the existing Agentic GraphRAG architecture

**Expected outcomes:**
* Integrated fine-tuning capability within Agentic GraphRAG
* UI enhancements focused on usability and user experience

**Skills required/preferred:**
* Deep Learning and Generative AI experience
* Familiarity with popular open-source GenAI frameworks
* Strong programming skills
* Docker and Kubernetes experience
* Experience on Intel platforms (Core Ultra preferred)
* UI development experience

**Mentors:**
[Pankaj Singh](https://github.com/14pankaj), [Krishna Murthi](https://github.com/krish918)

**Size of project:**
350 hours

**Difficulty:**
Hard

### 19. Tuning Tool for Balancing Performance vs. Accuracy in Video Summarization

**Short description:**
Video summarization accuracy is closely tied to compute and memory requirements. Higher accuracy typically demands more resources. This project aims to build a tuning tool that accepts a target accuracy for a given video and estimates the required compute and memory resources with over 80% confidence.

Participants may propose multiple approaches, analyze their pros and cons, and choose one in collaboration with mentors. The project will extend the existing [video-search-and-summarization](https://github.com/open-edge-platform/edge-ai-libraries/tree/main/sample-applications/video-search-and-summarization) sample application and required microservices.

**Expected outcomes:**
* A tuning tool integrated into the OEP repository (edge-ai-libraries/tools)
* Complete documentation and deployment assets
* A user-friendly UI

**Skills required/preferred:**
* Deep Learning and GenAI experience
* Open-source GenAI framework familiarity
* Strong coding skills
* Docker and Kubernetes experience
* Intel platform experience (Core Ultra preferred)
* UI development experience

**Mentors:**
[Krishna Murthi](https://github.com/krish918), [Vinod B](https://github.com/vkb1)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 20. Automated Video and Audio Redacting/Censorship Pipeline

**Short description:**
This project proposes a new sample application leveraging multiple Open Edge Platform (OEP) libraries and components (such as DL Streamer and audio transcription, VLM Serving etc.) to enable automated redacting, censorship or editing out portions of video or audio content.
* Input: Video or audio (with defined size limits).
* Processing:
    * Pipeline processes and create transcripts of the video/audio. 
    * The undesired part of the transcript. We define undesired to be as follows:
        * Violent
        * Abusive 
        * Confidential - These parts need to be identified and deleted. With that, the corresponding segment/chunk in the video/audio should be impacted. An LLM based reasoning should be used here to identify the undesired part and proceed further.
        * LLM Fine-tuning on such undesired content might be required if no such open-source models are available or sufficient.
        * An easier version would be to manually identify the undesired content from the audio/video transcript.
        * An even interesting version could be to use visual understanding of violence in case of videos - to decide on censoring instead of relying on audio transcripts to make the decision.
* Output: Video or audio with censored, redacted or edited out part.

**Expected outcomes:**
A new sample application which allows users to provide video or audio as an input and automatically edits out audio or video content based on the transcript text or visual understanding based on defined criteria. 

**Skills required/preferred:**
* Audio/Video Codec Understanding
* Basic understanding of popular 
* Experience working with open-source Vision Models and Audio models 
* UI or CLI Development Skills
* Understanding of open-source LLMs and experience with deploying and getting inferences 
* Fine-Tuning of LLMs
* Understanding of build tools and deployments of an end-to-end application, espacially LLM based applications
* Understanding of Microservices architecture - tradeoffs of microservices vs. Monoliths and some experience with building/deploying them. 

**Mentors:**
[Krishna Murthi](https://github.com/krish918), [Pankaj Singh](https://github.com/14pankaj), [Raghavendra Bhat](https://github.com/bharagha)

**Size of project:**
350 hours

**Difficulty:**
Medium to hard

### 21. Unified Web-based GUI Tool for Building and Deploying Sample Apps in Edge AI Suites

**Short description:**
Develop a containerized, web based orchestration and management interface that automatically discovers, introspects, and parses sample applications across the open edge platform/edge ai suites and open edge platform/edge ai libraries repositories. The platform will provide a unified control plane for inspecting application metadata, validating prerequisites, and building or deploying workloads using Docker Compose or single node k3s (Kubernetes).
 
As the number of sample applications grows across domains such as manufacturing, retail, and metro, the lack of a centralized entry point introduces significant friction, requiring users to manually navigate scattered documentation to evaluate compatibility, resource requirements, and deployment steps. This tool addresses that gap by offering a single, coherent interface for application discovery and deployment lifecycle management.

In addition, the system will instrument deployments to capture and report system level resource utilization metrics—including XPU, memory, and network I/O—providing comparative insights into pre  and post deployment resource consumption to aid performance analysis and capacity planning.

**Expected outcomes:**
* Support for end to end build and deployment workflows using Docker Compose and single node k3s, with centralized metadata inspection.
* A user-friendly UI

**Skills required/preferred:**
* Strong coding skills
* Docker and Kubernetes experience
* Intel platform experience (Core Ultra preferred)
* UI development experience (React JS)
* Open-source GenAI framework familiarity

**Mentors:**
[Vinod B](https://github.com/vkb1), [Sathyendran Vellaisamy](https://github.com/sathyendranv)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 22. Real-Time Video Analytics for Retail Theft Detection and Prevention

**Short description:**
Store theft significantly impacts retailers' profitability, requiring advanced video analytics solutions to identify suspicious behavior and shoplifting activities. This project aims to build comprehensive video pipelines capable of detecting theft-related actions and gestures from staff and customers using surveillance cameras, staff body cameras, and specialist cameras across the store. The system must detect specific theft activities including consumption of food prior to checkout and suspicious behaviors such as concealing items, leaving the store without paying, employees removing security tags outside the checkout area, and staff leaving through emergency exits. The system will use Vision Language Models (VLMs) for scene understanding and contextual analysis, enabling contextual video retrieval based on specific queries (example: "Man with a white shirt between 2pm and 4pm" or "customer concealing item in coat pocket on Monday"). The entire pipeline must operate on edge computing infrastructure with real-time storage and replay capabilities.

**Expected outcomes:**
* Multi-camera video analytics pipeline for real-time theft detection
* VLM integration for scene captioning and contextual video retrieval
* Real-time detection of suspicious behaviors (concealing items, unpaid exits, tag removal)
* Video storage system with replay capabilities and contextual search
* Edge computing deployment with performance optimization
* Comprehensive metrics including pipeline latency, VLM latency, throughput, and power consumption
* System monitoring for memory, CPU, GPU, and NPU utilization

**Skills required/preferred:**
* Computer Vision and Deep Learning experience
* Vision Language Models (VLMs) and multimodal AI
* Video analytics and real-time processing
* Edge computing and optimization techniques
* Strong programming skills (Python)
* Understanding of surveillance systems and video codecs
* Docker and containerization experience
* Intel platform experience (Core Ultra preferred)

**Mentors:**
[Jitendra Kumar Saini](https://github.com/sainijit), [Sachin Sharma](https://github.com/sachinkaushik), [Avinash Reddy Palleti](https://github.com/avinash-palleti)

**Size of project:**
350 hours

**Difficulty:**
Hard

### 23. Multi-Language Speech Recognition System for Noisy Retail Environments

**Short description:**
Interactive kiosks in retail environments operate in noisy, high-traffic conditions where robust audio processing is essential for effective customer assistance. This project focuses on building an optimized voice pipeline that reduces word error rates and improves speech interaction accuracy for self-service kiosks. The system must handle speech recognition, sentiment analysis, and speaker diarization while processing customer queries against a knowledge base. Additionally, the pipeline should integrate camera-based audience measurement and support multiple languages to serve diverse customer populations. The entire solution must operate efficiently on edge computing infrastructure with comprehensive performance monitoring.

**Expected outcomes:**
* Robust speech recognition pipeline optimized for noisy retail environments
* Integrated sentiment analysis and speaker diarization capabilities
* Multi-language support for diverse customer interactions
* Customer query processing system with knowledge base integration
* Camera integration for audience measurement and context awareness (people counting, queue management, engagement tracking, occupancy detection)
* Performance optimization for edge deployment with low latency
* Comprehensive metrics including word error rate, pipeline latency, and throughput
* System monitoring for memory, CPU, GPU, and NPU utilization

**Skills required/preferred:**
* Speech Recognition and Audio Processing experience
* Natural Language Processing and sentiment analysis
* Multi-language speech systems development
* Edge computing and real-time processing
* Strong programming skills (Python, audio libraries)
* Experience with speech recognition frameworks (Whisper, Wav2Vec, etc.)
* Camera integration and computer vision basics
* Docker and containerization experience
* Intel platform experience (Core Ultra preferred)

**Mentors:**
[Jitendra Kumar Saini](https://github.com/sainijit), [Sachin Sharma](https://github.com/sachinkaushik), [Avinash Reddy Palleti](https://github.com/avinash-palleti)

**Size of project:**
350 hours

**Difficulty:**
Medium

### 24. Edge Orchestrator Agentic AI Integration

**Short description:**

Improve the Edge Manageability Framework by adding an agentic AI component. The agentic AI would be responsible for taking a natural language query such as “onboard node <serial-number> and deploy wordpress on it” and generate a series of steps that would carry out those actions. It would evaluate the result and take corrective action if a step fails. The agentic interface should be presented in a visual manner, such as a dashboard. 

**Expected outcomes:**
* New dashboard pages and widgets, could be integrated into EMF or side-by-side in a native UI provided by Agentic AI toolset. 
* Agentic AI backend 
* Demonstrate three multi-step workflows, for example. 
  * “Onboard an edge node and deploy an application” 
  * “Look for broken applications and re-deploy them” 
  * “Migrate applications from one region to another” 
* Documentation and demo walkthrough 

**Skills required/preferred:**
Agentic AI, API integration, Go Programming, Optional Javascript/Typescript and UI design. 

**Mentors:**
[Scott Baker](github.com/scottmbaker), [Russel Callen](github.com/effndc) 

**Size of project:**
350 hours

**Difficulty:**
Hard

### 24. AI-based Edge Node Diagnostic Tool

**Short description:**

Create a tool that evaluates logs and metrics from Edge nodes and identifies anomalies, suggesting the root cause of issues. For example, it could identify a workload that has run away consuming too many resources or identify problems with network issues. 

**Expected outcomes:**
* AI tool for edge node / log file analysis 
* Retrieval of logs from opentelemetry-compatible endpoint 
* Demonstrate three diagnostic results, such as 
  * Excessive resource consumption / Resource exhaustion 
  * Firewall misconfiguration / Network connectivity issue 
  * Hardware device fault / Driver failure 
* Tests and documentation 

**Skills required/preferred:**
Go, distributed systems, security practices, AI analysis

**Mentors:**
[Scott Baker](github.com/scottmbaker), [Russel Callen](github.com/effndc) 

**Size of project:**
350 hours

**Difficulty:**
Hard

### 25. OpenVINO Profiling using VTune & GTPin

**Short description:**

Profiling AI model performance is a tedious and time-consuming task. Intel’s VTune provides great level of details at the high level as well as Intel’s GTPin tool provides kernel and instruction level details. This project focus on developing a GTPin plugin to find correlation between instruction level matrices and GPU stats, to identify the hotspots in the kernel and provide guidance on improving kernel level performance.

**Expected outcomes:**
Leverage Intel OpenVino & Intel tools with custom developed plugin to automatically identify bottlenecks in GPU kernels in LLM, VLM, VLA models

**Skills required/preferred:**
Strong in C/C++, GPU programming, GPU kernel, exposure to GPU profiling tools, AI SW execution pipeline, compiler experience is a plus

**Mentors:**
Selvakumar Panneer, Pramit Biswas

**Size of project:**
175 hours

**Difficulty:**
Hard

### 26. Real2Sim in Robotics

**Short description:**

This project focus on developing a SW pipeline to capture real world through smartphone camera and seamlessly import that to 3D simulation software (Gazebo / Genesis) in true scale to train a virtual robot to navigate in the virtual world setup.

**Expected outcomes:**
Showcase virtual robot (AMR, Humanoid) navigate to the instructed destination within a 3D virtual environment captured from real world.

**Skills required/preferred:**
Python programming, Exposure to 3D visual representation (URDF, 3DGS etc), 3D reconstruction techniques, Hands on with Gazebo simulation, exposure to Colmap/Blender/Unreal3D is a plus.

**Mentors:**
Mruthunjayya Mruthunjayya, Selvakumar Panneer

**Size of project:**
175 hours

**Difficulty:**
Medium to Hard