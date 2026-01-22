Spend your summer doing something exciting and valuable for the open-source community, and join Google Summer of Code. Read more about how the program works on [this page](https://summerofcode.withgoogle.com/).

## Announcements

Please subscribe [this discussion](https://github.com/orgs/open-edge-platform/discussions/2) and check it regularly for important announcements. 

## Prerequisite task

Please ask the project mentors if there is any prerequisite task assigned to the project.

## Application Template

**Purely AI-generated applications are not allowed and will result in disqualification. Applicants must author their submissions themselves and be able to fully explain all content. AI tools may only be used to check grammar, punctuation, or slightly improve language style; they must not generate ideas, write sections of the application, or replace the applicant’s own reasoning. Submissions that appear to be primarily AI-generated will be rejected. The guiding principle is that AI may assist in polishing your application, but it cannot replace your thinking, creativity, or voice.**

Your application should consist of the following parts:

1. About you
    1. Your full name
    2. Your university/current enrollment
    3. The timezone you live/work in
    4. Short bio
    5. Your experience in programming
    6. Your experience in technologies required for the project
2. About the project
    1. What is your choice?
    2. Why did you choose this specific idea?
    3. How much time do you plan to invest in the project? 
    4. Provide an abstract of the solution
    5. Provide a detailed timeline of how you want to implement the project (include the main points you want to cover and dates)
3. General questions
    1. How do you know Open Edge Platform?
    2. What do you know about Open Edge Platform? 
    3. Have you already contributed to any of the Open Edge Platform projects? (please include links)
    4. How could you apply it to your professional development?
    5. Describe any other career development plan you have for the summer in addition to GSoC.
    6. Why should we pick you?
4. Prerequisites
    1. Link to any code you wrote in the past
    2. Prerequisite task results (if task was specified by the mentors)

Proposal examples can be found [here](https://google.github.io/gsocguides/student/proposal-example-1) and [here](https://google.github.io/gsocguides/student/proposal-example-2). Please get in touch with us early to discuss your application with the mentor.

The proposal must be uploaded to the GSoC website **during the GSoC contributor application period** (according to the dates in [timeline](https://developers.google.com/open-source/gsoc/timeline)) and **have the same name as the project** (that will prevent your submission from being missed).

## Project ideas for 2026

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

## Contribution guidelines

Please ask the mentors for the code contribution guidelines for the project you apply for.

### AI Usage Policy for Google Summer of Code Contributions

This policy defines acceptable use of AI tools in GSoC contributions to ensure code quality, accountability, and learning outcomes.
Core Rules

1. Ownership and understanding

    * Contributors must fully understand and be able to explain all submitted changes.

2. No raw AI output

    * All AI-assisted content must be reviewed, modified, and owned by the contributor.
    * Non-conforming, unnecessary, or low-quality code must be rewritten or removed.

3. Build and test requirements

    * All changes must compile.
    * Appropriate tests must be added and must pass.
    * Untested or unbuilt code is not acceptable.

4. AI is an assistant, not an author

    * AI may be used only for research, learning, understanding, and test exploration.
    * AI must not be the primary problem-solving or code-generating mechanism.

**Please note the final decision of accepting code written with the help of AI is up to the project mentor.**

### Using git and GitHub

If you're unfamiliar with git and GitHub, check out this [blog](https://medium.com/openvino-toolkit/how-to-contribute-to-an-ai-open-source-project-c741f48e009e). The blog is about contributing to OpenVINO toolkit, but the workflow is the same for all projects.

## Contact us

1. Open Open Edge Platform [discussions tab](https://github.com/orgs/open-edge-platform/discussions)
2. Start [a new discussion](https://github.com/orgs/open-edge-platform/discussions/new/choose) by pushing the green button (if you cannot see the button, it means you're not logged in)
3. Select a "Google Summer of Code" category
4. Ask your question (please be aware everything you post there is publicly available)
5. Tag the mentor to whom you address your question (the mentors are specified for all project ideas)

Please get in touch with us early to discuss your application with the mentor. Mentors will do their best to reply to all contributors, but due to a large contributor interest this year, they may not be able to respond to all inquiries.