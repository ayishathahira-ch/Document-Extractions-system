# Cloud-Native Document Extraction Platform

A scalable, cloud-native document extraction backend that dynamically routes uploaded documents to specialized extraction microservices based on document type and user configuration. The system supports usage-based billing, credit tracking, and extensible document types without frontend changes.

🔗 **Live Demo:** (https://iohdocxtract.proxyvally.com/)

---

## 🚀 Features

- **Dynamic Document Type Handling**
  - Document types and extraction APIs are fully database-driven.
  - New document types can be added without redeploying the frontend.

- **Microservice-Based Architecture**
  - Each document type is processed by an independent extraction service.
  - Central gateway routes requests dynamically based on configuration.

- **Credit-Based Usage Billing**
  - Per-page credit deduction with configurable pricing.
  - Supports free trials and multiple credit plans.

- **User-Specific Workflows**
  - Global document types available to all users.
  - Additional, user-specific extraction APIs supported without overrides.

- **Secure File Processing**
  - Documents uploaded and stored in Google Cloud Storage.
  - Stateless processing via Google Cloud Run.

- **Automated Output Generation**
  - Extracted data returned as structured JSON.
  - Supports dynamic JSON-to-Excel report generation.

---
---

## 🛠️ Tech Stack

- **Backend:** Python, FastAPI
- **Database:** PostgreSQL
- **Cloud & DevOps:** Google Cloud Run, Google Cloud Storage, Docker
- **Data Processing:** JSON, Excel Automation
- **APIs:** REST, Multipart/Form-Data

---



---

## ⚙️ How It Works

1. User uploads a document and selects a document type.
2. Backend fetches document configuration and pricing from the database.
3. Request is dynamically routed to the corresponding extraction microservice.
4. Pages are counted and credits are deducted.
5. Extracted data is returned as structured JSON or Excel.

---

## 🔐 Configuration

- Document types, pricing, and API endpoints are stored in PostgreSQL.
- User-specific document types are additive and do not override global types.
- Cloud credentials and secrets are managed via environment variables.

---

## 📈 Use Cases

- Invoice and financial document extraction
- Identity and certificate processing
- Enterprise document automation workflows
- Usage-based document processing SaaS platforms

---

## 📌 Future Enhancements

- Authentication and role-based access control
- Async processing with job queues
- Webhook support for extraction completion
- Advanced analytics and billing dashboards

---

## 📄 License

This project is intended for educational and demonstration purposes.  
Feel free to adapt and extend it for your own use.




