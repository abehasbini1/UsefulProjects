# Superior Inventory Manager Enterprise Edition

A robust, full-stack inventory request and management system. Designed with a **Client-Server architecture**, it ensures that database credentials remain secured on the server while providing a modern, high-performance GUI for end-users over a Local Area Network (LAN).

## System Architecture

The application is built on a secure three-tier architecture to maximize data integrity and performance:

1. **Frontend (CustomTkinter):** A modern desktop client installed on workstations that communicates asynchronously with the API to perform inventory operations.
2. **Backend (FastAPI):** Hosted centrally on the server. It handles business logic, password hashing, MS Teams communication, and role-based validation.
3. **Database (MySQL):** The central relational source of truth for parts, user credentials, and transaction logs.

## ✨ Features

* **Secure Authentication:** Password hashing and protection using industry-standard cryptography.
* **Role-Based Access Control (RBAC):**
    * 👑 **Admins:** Manage system users and view comprehensive audit logs.
    * 🔧 **Cage Operators:** Update physical stock levels and approve/deny pending requests.
    * 👤 **Standard Users:** Browse active inventory and submit part requests via a virtual "Request Cart."
* **Microsoft Teams Integration:** Instant automated notifications sent to target channels for new part requests and critical stock updates via Webhooks.
* **Audit Logging:** Every stock modification is automatically recorded in a immutable `transaction_history` table for accountability.

## 🛠️ Tech Stack

* **GUI Framework:** CustomTkinter (Modernized Python UI)
* **API Framework:** FastAPI (Asynchronous High-Performance Python Backend)
* **Database:** MySQL (Relational Data Storage)
* **Security & Auth:** Passlib / Cryptography (Secure Hashing)
* **Packaging:** PyInstaller (Executable bundling for Windows environments)

---

## ⚙️ Deployment & Setup

### 1. Server Configuration

On the server machine:

1. Configure a `.env` file in the backend directory containing: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, and `TEAMS_WEBHOOK_URL`.
2. Start the API application:
```bash
uvicorn main_api:app --host 0.0.0.0 --port 8000
