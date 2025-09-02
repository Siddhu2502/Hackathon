# KMKM: Securing Digital Trust, Agent by Agent - The Autonomous KYC Lighthouse

<p align="center">
  <img src="logoimage.png" alt="KMKM Project Banner"/>
</p>

## Project Description

KMKM (Know-Me-Know-Me) is a fully-functional, secure, multi-agent platform designed to solve the digital identity crisis. In today's internet, platforms are vulnerable to **Sybil Attacks** (one user creating many fake accounts), forcing them to collect invasive user data for verification. This creates a massive privacy risk for users.

Our solution is a new trust layer for the internet. A user verifies their identity *once* with our team of specialized AI agents and is issued a single, secure, and reusable **KMKM ID**. Platforms can then verify a user is real and unique by checking this ID, without ever needing to see or store the user's sensitive documents. KMKM separates the **act of verification** from the **act of service access**, making the internet safer for everyone.

---

## Team & Hackathon Challenge

*   **Member:** Siddharth
*   **Hackathon Challenge:** This project was built for the Global MCP Hackathon and addresses the "Secure Multi-Agent Systems" theme 3.

---

## What's been Built

We built an end-to-end system composed of five independent microservices, each acting as a specialized agent in an orchestrated workflow:

1.  **`clientDome` (The Orchestrator):** A user-facing conversational agent that guides the user, manages the workflow, and orchestrates the other agents.
2.  **`aadharDome` (Extractor Agent):** An AI-powered specialist for extracting and verifying data from Aadhaar cards.
3.  **`panDome` (Extractor Agent):** An AI-powered specialist for extracting and verifying data from PAN cards.
4.  **`marksheetDome` (Extractor Agent):** An AI-powered specialist for extracting and verifying data from educational marksheets.
5.  **`validatorDome` (The Final Authority):** An AI-powered agent that audits the work of the extractors, performs a final cross-verification, makes the approval decision, and persists the new identity to a database.

The entire system is bound by a **Zero-Trust security model**, where every agent-to-agent call is authenticated and authorized using M2M JWTs from **Descope**.

### How to Run It

For detailed, step-by-step instructions on how to clone, configure, and run the entire multi-agent system, please see our comprehensive guide:

➡️ **[INSTRUCTIONS.md](./INSTRUCTIONS.md)**

---

## Demonstration Videos

I've have prepared two videos: a polished presentation explaining the "why" and a live technical demo showing the "how."

| Presentation (The Story) | Live Technical Demo (The Proof) |
| :---: | :---: |
| **[Watch the Presentation](https://youtu.be/uWRfLp1O-zA)** | **[Watch the Live Demo](https://youtu.be/4T5M92fvPlo)** |

<!-- Note: Create simple thumbnails (screenshots of your slides/demo) and upload them to a service like Imgur to use in the links above -->

---

## Tech Stack

*   **Backend:** Java 21+, Spring Boot 3+, Project Reactor (for asynchronous orchestration)
*   **Authentication:** **Descope** (User Login & Secure M2M OAuth2 `client_credentials` Flow)
*   **AI:** **Google Gemini API** (Multimodal analysis for data extraction and validation)
*   **Database:** H2 In-Memory Database with Spring Data JPA
*   **Frontend:** Thymeleaf, HTML, CSS, JavaScript
*   **Architecture:** Microservices, Git Submodules
*   **Diagrams:** PlantUML & Mermaid

---

## What could be done with more time

*   **Add More Specialist Agents:** Expand the system with new agents for other document types like Passports or Driver's Licenses and verify the legitimacy not only with agents but also official government sites
*   **Enhance Agent Orchestration:** Integrate a formal agent framework like LangGraph to manage more complex, conditional workflows between agents.
*   **Strengthen Data Privacy:** Refine the data flow so that the `clientDome` orchestrator only handles pointers to data, further adhering to the Principle of Least Privilege.
*   **A proper database and reporting mechanism:** Implement a robust database solution and create comprehensive reporting tools for better insights and analytics.
*   **API for verification:** Develop a dedicated API for external systems to verify the authenticity of a user's KMKM ID without exposing sensitive data.