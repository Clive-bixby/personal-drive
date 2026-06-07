# ☁️ PersonalDrive

<div align="center">

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![Django](https://img.shields.io/badge/Django-5.1-green)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-API-red)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![AWS S3](https://img.shields.io/badge/AWS-S3-orange)
![Celery](https://img.shields.io/badge/Celery-Async%20Tasks-green)
![Redis](https://img.shields.io/badge/Redis-Task%20Queue-red)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector%20Database-purple)
![Gemini](https://img.shields.io/badge/Gemini-AI%20Powered-blue)

### AI-Powered Cloud Storage Platform with Intelligent Document Search

A modern cloud storage application inspired by Google Drive, featuring secure file storage, folder management, team collaboration, document sharing, and Retrieval-Augmented Generation (RAG) powered document querying.

</div>

---

# 🚀 Overview

PersonalDrive is a full-stack cloud storage backend built with Django and Django REST Framework.

Beyond traditional file storage, it enables users to:

- 📁 Organize files in folders
- 👥 Collaborate through groups
- 🔗 Share files privately or publicly
- ☁️ Store files in AWS S3
- 🤖 Ask questions about uploaded documents using AI
- 📚 Search document contents through vector embeddings
- ⚡ Process files asynchronously using Celery

The platform combines cloud storage with AI-powered document intelligence. :contentReference[oaicite:0]{index=0}

---

# ✨ Core Features

## 👤 Authentication & User Management

- Email/Password Registration
- Google OAuth Login
- Email Verification
- JWT Authentication
- Access & Refresh Tokens
- Secure Cookie-Based Sessions
- User Profile Management
- Storage Usage Tracking

---

## 📁 File Management

- Upload Files
- Delete Files
- Search Files
- View Folder Contents
- File Metadata Tracking
- File Type Detection
- File Size Monitoring
- Storage Limits Enforcement

---

## 📂 Folder Management

- Create Nested Folders
- Folder Hierarchy Support
- Root Folder Generation
- Folder Content Retrieval
- Folder Search

---

## 🔗 File Sharing

### Private Sharing

Share files directly with specific users via email.

### Public Sharing

Make files accessible through public links.

### Shared Files Dashboard

View all files shared with a user.

---

## 👥 Team Collaboration

### Groups

- Create Groups
- Invite Members
- Assign Admins
- Shared Group Storage

### Group Files

- Upload Files to Groups
- Shared Folder Structure
- Permission-Based Access

---

## 🤖 AI Document Intelligence

Upload documents and ask questions about their contents.

Supported document types:

- PDF
- DOCX
- TXT

Features:

- Semantic Search
- Vector Embeddings
- Retrieval-Augmented Generation (RAG)
- Context-Aware Responses
- AI-Powered Q&A

Powered by:

- Pinecone
- LangChain
- Gemini
- HuggingFace Embeddings

---

# 🏗️ System Architecture

```text
                    ┌────────────────┐
                    │   Frontend     │
                    └───────┬────────┘
                            │
                            ▼
                 ┌────────────────────┐
                 │ Django REST API    │
                 └───────┬────────────┘
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼

 PostgreSQL          AWS S3          Celery + Redis
(Database)      (File Storage)      (Background Jobs)

                         │
                         ▼

                Pinecone Vector DB
                         │
                         ▼

                 Gemini AI Engine
```

---

# 🛠️ Tech Stack

| Category | Technology |
|-----------|------------|
| Backend | Django 5 |
| API Framework | Django REST Framework |
| Database | PostgreSQL |
| Authentication | JWT (SimpleJWT) |
| Cloud Storage | AWS S3 |
| Async Processing | Celery |
| Message Broker | Redis |
| Vector Database | Pinecone |
| AI Models | Gemini 2.0 Flash |
| Embeddings | HuggingFace |
| RAG Framework | LangChain |
| Deployment Ready | Gunicorn + Nginx |

---

# 📦 Key Capabilities

## Storage System

```text
User
 ├── Root Folder
 │
 ├── Documents
 │    ├── Resume.pdf
 │    └── Notes.docx
 │
 ├── Images
 │
 └── Projects
      └── Research
```

---

## AI Document Query Flow

```text
Upload File
      │
      ▼
Parse Document
      │
      ▼
Chunk Text
      │
      ▼
Generate Embeddings
      │
      ▼
Store in Pinecone
      │
      ▼
User Question
      │
      ▼
Similarity Search
      │
      ▼
Gemini Response
```

---

# 📁 Project Structure

```bash
PersonalDrive/
│
├── PersonalDrive/
│   ├── settings.py
│   ├── urls.py
│   ├── celery.py
│   └── wsgi.py
│
├── users/
│   ├── models.py
│   ├── serializers.py
│   ├── auth_class.py
│   ├── views/
│   └── tasks/
│
├── storage/
│   ├── models.py
│   ├── serializers.py
│   ├── views/
│   ├── tasks/
│   └── signals.py
│
├── utils/
│   ├── file_parser.py
│   ├── s3_utils.py
│   └── temp_file.py
│
├── requirements.txt
└── manage.py
```

---

# 🗄️ Database Models

## User

```text
User
├── Email
├── First Name
├── Last Name
├── Authentication Type
├── Profile Picture
├── Storage Usage
└── Verification Status
```

---

## Folder

```text
Folder
├── Name
├── Owner
├── Group
├── Parent Folder
└── Created At
```

---

## File

```text
File
├── Name
├── File Type
├── Size
├── Access Level
├── Owner
├── Folder
├── Shared Users
└── Created At
```

---

## Group

```text
Group
├── Owner
├── Admins
├── Members
└── Shared Storage
```

---

# 🔐 Security Features

### Authentication

- JWT Access Tokens
- Refresh Tokens
- Secure HTTP-Only Cookies
- Email Verification

### Authorization

- User-Level File Ownership
- Folder Access Control
- Group Permissions
- Shared Resource Validation

### Storage Protection

- AWS S3 Private Storage
- Presigned URL Access
- Storage Quota Enforcement

---

# 🌐 API Endpoints

## Authentication

| Method | Endpoint |
|----------|-----------|
| POST | /api/v1/user/register |
| POST | /api/v1/user/tokens |
| POST | /api/v1/user/token/refresh |
| POST | /api/v1/user/google/auth |
| GET | /api/v1/user/verify_email/{token} |
| POST | /api/v1/user/logout |

---

## User

| Method | Endpoint |
|----------|-----------|
| GET | /api/v1/user/get_user |
| GET | /api/v1/user/list/verified |
| GET | /api/v1/user/list/users |

---

## File Storage

| Method | Endpoint |
|----------|-----------|
| POST | /api/v1/storage/file/upload |
| DELETE | /api/v1/storage/file/upload |
| GET | /api/v1/storage/folder_content |
| GET | /api/v1/storage/shared_files |
| GET | /api/v1/storage/images |
| PUT | /api/v1/storage/file/update/share |
| GET | /api/v1/storage/file/search |

---

## Folder Management

| Method | Endpoint |
|----------|-----------|
| POST | /api/v1/storage/folder/create |
| GET | /api/v1/storage/folder_content |

---

## Group Management

| Method | Endpoint |
|----------|-----------|
| POST | /api/v1/user/group |
| GET | /api/v1/user/group |
| POST | /api/v1/storage/file/upload/group |

---

## AI Document Query

| Method | Endpoint |
|----------|-----------|
| POST | /api/v1/storage/file/query |

---

# ⚙️ Environment Variables

Create a `.env` file:

```env
ENV=DEVELOPMENT

JWT_SECRET_KEY=

DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
AWS_S3_REGION_NAME=

REDIS_URL=

PINECONE_API_KEY=
HF_TOKEN=
GOOGLE_API_KEY=

EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=

CORS_ALLOWED_ORIGINS=
ALLOWED_HOSTS=
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/personal-drive.git

cd personal-drive
```

## Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Apply Migrations

```bash
python manage.py migrate
```

---

## Start Redis

```bash
redis-server
```

---

## Start Celery Worker

```bash
celery -A PersonalDrive worker --loglevel=info
```

---

## Run Server

```bash
python manage.py runserver
```

---

# 🔮 Future Improvements

- 📱 Mobile Application Support
- 🎥 Video Preview Generation
- 📄 OCR Support
- 🤝 Real-Time Collaboration
- 🧠 Multi-Document Querying
- 🔔 Notifications
- 📊 Storage Analytics Dashboard
- 🐳 Docker Deployment
- ☸️ Kubernetes Deployment
- 🔍 Hybrid Search (Keyword + Vector)
- 🌍 Multi-Tenant Workspaces

---

# 👨‍💻 Author

### Aryan Yadav

Backend Developer • AI Engineer • Full Stack Developer

- GitHub: https://github.com/Clive-bixby
- LinkedIn: http://linkedin.com/in/aryan-yadav-27766121b

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork it

🚀 Build on top of it

🤝 Contribute

---

<div align="center">

Built with ❤️ using Django, AWS, Pinecone & Gemini AI

</div>
