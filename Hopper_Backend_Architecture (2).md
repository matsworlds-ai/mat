# 🧭 Hopper Project — Backend Architecture Onboarding

## 🎯 Project Overview
The **Hopper Project** is an editorial analysis and strategy dashboard developed for content teams at **RFE/RL**.  
It helps visualize how editorial topics, categories, and platforms align with audience archetypes and strategic goals.

The **frontend** (already developed in HTML, CSS, and vanilla JavaScript) provides a fully interactive UI.  
The **backend** will provide:
1. 🧑‍💻 **User authentication** (login/signup)
2. 💾 **Persistent data storage** (projects, categories, heatmaps)
3. 📤 **Data export/import** for user collaboration
4. ⚙️ **API endpoints** for future AI-assisted analytics

---

## 🧱 System Architecture Overview

```
┌───────────────────────────┐
│        Frontend (UI)      │
│  HTML + CSS + Vanilla JS  │
│  - Interactive map, heatmap
│  - Local state management │
│  - Auth + API calls       │
└──────────────┬────────────┘
               │ REST / JSON
               ▼
┌───────────────────────────┐
│        Backend API        │
│  Node.js (Express) or     │
│  Python (FastAPI)         │
│  - Auth routes (JWT)      │
│  - CRUD for configs       │
│  - Export / Import JSON   │
│  - AI analysis endpoints  │
└──────────────┬────────────┘
               │ ORM (Prisma / SQLAlchemy)
               ▼
┌───────────────────────────┐
│        Database           │
│  PostgreSQL / MongoDB     │
│  - users                  │
│  - categories             │
│  - configurations         │
│  - projects               │
└───────────────────────────┘
```

---

## ⚙️ Key Backend Components

### 1. **Authentication**
- JWT (JSON Web Token) for secure sessions  
- bcrypt for password hashing  

**User model:**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "password_hash": "...",
  "name": "John Doe",
  "createdAt": "2025-11-10"
}
```

**Endpoints**
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/auth/register` | Create new user |
| POST | `/api/auth/login` | Authenticate user |
| GET | `/api/auth/profile` | Return user info |

---

### 2. **Configurations & Projects**
Each configuration stores the user’s dashboard layout, topics, and settings.

**Configuration structure:**
```json
{
  "id": "uuid",
  "userId": "uuid",
  "name": "Q1 2025 Strategy",
  "platform": "instagram",
  "categories": [
    { "name": "Culture", "x": 10, "y": 30, "size": 65, "articles": 120 },
    { "name": "Politics", "x": 85, "y": 90, "size": 75, "articles": 320 }
  ],
  "createdAt": "2025-11-10"
}
```

**Endpoints**
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/configs` | List user configurations |
| POST | `/api/configs` | Save new configuration |
| GET | `/api/configs/:id` | Retrieve configuration |
| PUT | `/api/configs/:id` | Update configuration |
| DELETE | `/api/configs/:id` | Delete configuration |

---

### 3. **Export / Import System**

#### 🟢 Export Data
Users can export their configurations or entire dashboard state.

**Flow:**
- Frontend sends `GET /api/configs/export`
- Backend compiles all user data → returns `.json` file for download

**Example response:**
```json
{
  "user": "user@example.com",
  "exportedAt": "2025-11-10",
  "data": {
    "configs": [...],
    "projects": [...]
  }
}
```

#### 🔵 Import Data
Other users can import this file to duplicate or merge dashboards.

**Flow:**
- Frontend uploads `.json` via `POST /api/configs/import`
- Backend validates file, reassigns ownership to importing user, saves data to DB

**Example request:**
```json
{
  "data": {
    "configs": [...],
    "projects": [...]
  }
}
```

---

### 4. **Category & Platform Data**
Frontend currently uses hardcoded JavaScript objects (`platformData`).  
Backend will serve these as JSON and allow updates through API.

**Endpoints**
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/platforms/:platform/categories` | Get platform categories |
| POST | `/api/platforms/:platform/categories` | Update category data |

---

## 🔐 Data Flow Overview

1. **User logs in** → frontend stores JWT token.  
2. **User edits dashboard** → frontend updates local state.  
3. **User clicks "Save"** → frontend sends full dashboard state to `POST /api/configs`.  
4. **User clicks "Export"** → backend returns `.json` file.  
5. **Another user imports** → sends file to `POST /api/configs/import`.  
6. **Frontend reloads data** from `GET /api/configs` to restore dashboard.

---

## 🧠 Suggested Tech Stack

| Layer | Recommended Tools | Purpose |
|-------|--------------------|----------|
| Backend Framework | **Node.js + Express** | REST API |
| Database | **PostgreSQL** | Persistent data storage |
| ORM | **Prisma** | Schema & queries |
| Auth | **JWT + bcrypt** | Secure user management |
| File Handling | **Multer** | Import/Export JSON files |
| Hosting | **Render / Vercel / AWS** | Deployment |
| Future AI Layer | **OpenAI / Local ML Models** | Smart analysis |

---

## 🧩 Backend Folder Structure Example

```
/backend
│
├── src
│   ├── app.js                 # Main entry point
│   ├── routes
│   │   ├── auth.js            # /api/auth
│   │   ├── configs.js         # /api/configs CRUD + import/export
│   │   └── categories.js      # /api/platforms endpoints
│   ├── controllers
│   │   ├── authController.js
│   │   ├── configController.js
│   │   └── categoryController.js
│   ├── models
│   │   ├── user.js
│   │   ├── config.js
│   │   └── category.js
│   └── middleware
│       ├── authMiddleware.js  # JWT verification
│
├── prisma/schema.prisma        # Database models
├── package.json
└── .env
```

---

## 🧩 Database Schema Overview (Simplified)

**User Table**
| Field | Type |
|-------|------|
| id | UUID |
| name | String |
| email | String |
| password_hash | String |

**Configuration Table**
| Field | Type |
|-------|------|
| id | UUID |
| userId | UUID (FK to user) |
| name | String |
| platform | String |
| categories | JSON |
| createdAt | DateTime |

**Project Table**
| Field | Type |
|-------|------|
| id | UUID |
| userId | UUID (FK to user) |
| name | String |
| relatedConfigs | JSON |
| createdAt | DateTime |

---

## 🚀 Next Steps for Backend Developer

1. **Initialize project**
   ```bash
   npm init -y
   npm install express prisma @prisma/client bcrypt jsonwebtoken multer cors dotenv
   npx prisma init
   ```

2. **Create database schema** in Prisma.  
3. **Build authentication routes** with JWT.  
4. **Implement configuration CRUD** endpoints.  
5. **Add export/import routes** for `.json` files.  
6. **Connect frontend functions (`saveHeatmapConfiguration`, `import/export`)** to these APIs.  
7. **Test saving, loading, and sharing data between users.**

---

## 🧩 Future Extensions

- **AI-assisted analysis**: endpoint `/api/ai/analyze-category`
- **Team sharing & permissions**
- **Version history**
- **Activity logs**
- **Automated reporting (PDF or charts)**

---

**Document Author:**  
*Hopper Project – System Architecture Guide (2025)*  
Prepared for backend integration and data persistence development.
