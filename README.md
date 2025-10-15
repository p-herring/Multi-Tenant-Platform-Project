# Multi-Tenant Portal Project

Welcome to the Multi-Tenant Portal Project! This README provides an overview of the folder structure, purpose of each folder, and guidance for developers and future team members.

---

## **Project Overview**
This project aims to build a multi-tenant portal for internal technicians and client IT contacts, integrating:
- Ticketing
- Monitoring (devices, patch compliance)
- Knowledge Base access
- Security metrics (M365 Secure Score, risky users)
- Sales and opportunity tracking
- Client self-service features
- Optional AI/Chatbot assistance

The project is modular: backend, frontend, database, tests, deployment, and documentation are separated to make development, testing, and future scaling easier.

---

## **Folder Structure and Purpose**

### **00_Documents/**
- **CheatSheets/** → Store project cheat sheets, high-level guides, PDFs, and DOCX versions.
- **Architecture/** → Diagrams, flowcharts, architecture notes.
- **Roadmap/** → Phase-by-phase plans, milestones, Gantt charts.
- **Specs/** → API specs, mock data schemas, normalization definitions.
- **MeetingNotes/** → Notes from project meetings, brainstorm sessions, or planning.

### **01_Backend/**
- **api_handlers/** → Modular handlers for each external system.
  - `connectwise/` → Handles ticketing API calls.
  - `ninja_rmm/` → Device & monitoring API handler.
  - `it_glue/` → Knowledge base API handler.
  - `prtg/` → Alert and monitoring handler.
  - `m365/` → M365 Secure Score & risky users API handler.
  - `sales/` → Sales & opportunity handler.
- **normalization/** → Standardizes data from all APIs for frontend consumption.
- **auth_rba/** → Authentication and role-based access logic.
- **background_jobs/** → Scheduled tasks, API polling, notifications.

### **02_Frontend/**
- **technician_portal/** → Frontend code for internal technicians.
- **client_portal/** → Frontend code for clients/IT contacts.

### **03_Database/**
- **mocks/** → Local mock databases (SQLite or JSON) for testing.
- **schema/** → Database schema definitions for production.

### **04_Chatbot/**
- **copilot/** → Scripts, AI integration, and logic for Chatbot / Copilot.
- **training_data/** → Mock or real training data for AI assistance.

### **05_Tests/**
- **unit_tests/** → Unit tests for backend and frontend modules.
- **integration_tests/** → Integration tests covering multiple modules.
- **mock_data_tests/** → Tests using mock data to validate functionality before real API integration.

### **06_Deployment/**
- **docker/** → Dockerfiles and docker-compose configurations.
- **k8s/** → Optional Kubernetes manifests for container orchestration.
- **scripts/** → Deployment and setup scripts.

---

## **Usage Notes**
- **Modular API design**: Each external system has its own handler to simplify swapping mock vs real APIs.
- **Normalized data**: All data is normalized to a standard schema so frontend can consume uniformly.
- **Role-Based Access (RBA)**: End users see only their data, IT contacts see company-wide, techs see multiple clients, managers see all.
- **Mock-first development**: Build using mock data before integrating real APIs to minimize roadblocks.
- **Documentation**: Keep README, cheat sheets, and architecture diagrams updated to maintain clarity for future devs.
- **Versioning**: Use `YYYYMMDD` in filenames for documents and mock data to track changes.

---

## **Getting Started**
1. Clone or copy the project folder into OneDrive for cross-device access.
2. Review cheat sheets and architecture notes under `00_Documents/`.
3. Begin with backend mocks in `01_Backend/api_handlers/` and database mocks in `03_Database/mocks/`.
4. Build frontend dashboards for technician and client portals using mock data.
5. Incrementally add security, sales, and self-service modules.
6. Integrate real APIs when ready, keeping schema consistent with mock data.

---

## **Contacts / Team Guidance**
- Document all decisions: why certain RBA choices were made, API structures, normalization details.
- Keep frontend UI consistent with design principles: traffic-light risk indicators, dashboards, widgets.
- Any future dev joining can pick up this README to understand folder purpose and next steps immediately.

