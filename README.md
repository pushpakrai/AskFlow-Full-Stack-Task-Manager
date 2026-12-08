
# 🚀 AskFlow — Full Stack Task Manager

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-Programming-239120?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Project Overview

**AskFlow** is a full-stack task management application
based on ASP.NET Core, React, TypeScript, and PostgreSQL.

The application provides an authenticated environment
for managing daily tasks, tracking completion status,
and organizing personal workflows through a responsive
web interface.

This portfolio project explores full-stack application
architecture, RESTful API development, authentication,
relational database integration, containerization,
and continuous integration practices.

---

## ✨ Key Features

- 🔐 User registration and JWT-based authentication
- 🔑 Password hashing using BCrypt
- 📝 Create, update, complete, and delete tasks
- 👤 User-specific task management
- 🌐 RESTful API architecture
- 🗄️ PostgreSQL database integration
- ⚛️ Responsive React user interface
- 🔄 API integration using React Query
- 📚 Swagger API documentation
- 🐳 Docker-based application setup
- ⚙️ Automated CI workflows using GitHub Actions

---

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|-------------|
| Backend | C#, .NET 8, ASP.NET Core Web API |
| Frontend | React 18, TypeScript, Vite |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | JWT Bearer Authentication, BCrypt |
| Styling | Tailwind CSS |
| State & API Management | React Query |
| API Documentation | Swagger / OpenAPI |
| Containerization | Docker, Docker Compose |
| Continuous Integration | GitHub Actions |
| Version Control | Git, GitHub |

---


### Architecture Overview

- **Frontend:** Provides the task dashboard and
  authentication interface.
- **Backend:** Handles API requests, authentication,
  and task management operations.
- **Database:** Stores user accounts and task records.
- **Authentication:** Uses JWT tokens to authorize
  protected API requests.
- **Infrastructure:** Uses Docker Compose to coordinate
  application services.

---

## 📂 Project Structure

```text
AskFlow-Full-Stack-Task-Manager/
│
├── .github/
│   └── workflows/          # Automated CI workflows
│
├── backend/                # ASP.NET Core Web API
│
├── frontend/               # React + TypeScript application
│
├── docker-compose.yml      # Container orchestration
├── .gitignore              # Git exclusions
├── LICENSE                 # MIT License
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure the following tools are installed:

- Git
- Docker and Docker Compose

For local development without Docker:

- .NET 8 SDK
- Node.js and npm
- PostgreSQL

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/pushpakrai/AskFlow-Full-Stack-Task-Manager.git

cd AskFlow-Full-Stack-Task-Manager
```

### 2️⃣ Run Using Docker

Build and start the application services:

```bash
docker compose up --build
```

### 3️⃣ Access the Application

| Service | URL |
|---------|-----|
| Frontend Application | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| Swagger API Documentation | http://localhost:5000/swagger |

To stop the application:

```bash
docker compose down
```

---

## 💻 Run Without Docker

Configure a running PostgreSQL instance, database
connection settings, and JWT settings before starting
the backend.

### Backend Setup

```bash
cd backend

dotnet restore

dotnet run
```

### Frontend Setup

Open a separate terminal:

```bash
cd frontend

npm install

npm run dev
```

Use the local URL displayed in the terminal.

---

## 🔗 REST API Endpoints

### 🔐 Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate and obtain JWT token |

### 📝 Task Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Retrieve authenticated user's tasks |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/{id}` | Update an existing task |
| DELETE | `/api/tasks/{id}` | Delete a task |

Protected endpoints require a valid JWT Bearer token.

```http
Authorization: Bearer <your_access_token>
```

---

## 🔒 Security

The application architecture includes:

- JWT-based authentication
- BCrypt password hashing
- Protected task management endpoints
- User-specific data access
- Authentication-based authorization

For production deployment, configure secure secrets,
HTTPS, and appropriate environment settings. Avoid
committing credentials or sensitive configuration
to the repository.

---

## ⚙️ CI & Containerization

### GitHub Actions

GitHub Actions provides automated workflows for
application build and integration processes.

### Docker

Docker and Docker Compose provide a consistent
environment for running the frontend, backend,
and database services.

---

## 🎯 Learning Objectives

This project focuses on:

- Full-stack application development
- C# and ASP.NET Core fundamentals
- REST API design and integration
- Entity Framework Core and PostgreSQL
- Authentication and authorization
- React and TypeScript development
- Docker-based application management
- GitHub Actions and CI practices
- Software engineering best practices

---

## 🗺️ Future Enhancements

- [ ] Task priorities and due dates
- [ ] Advanced task filtering and search
- [ ] Task categories and labels
- [ ] Analytics dashboard
- [ ] Automated unit and integration tests
- [ ] Dark mode support
- [ ] Cloud deployment
- [ ] Flutter mobile application

---

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

---

## 📜 License & Acknowledgments

This repository is based on the open-source
[Taskflow](https://github.com/miteshdekate93/taskflow)
project by Mitesh Dekate.

The original project is distributed under the MIT License.
See the [LICENSE](LICENSE) file for copyright and
licensing information.

---

## 👨‍💻 Maintainer

**Pushpak Rai**

Software Engineer | Backend & Full Stack Development

- 💼 [LinkedIn](https://linkedin.com/in/pushpak-rai-0ab3a3200)
- 🐙 [GitHub](https://github.com/pushpakrai)
- 📧 [Email](mailto:pushpakrai7@gmail.com)

---

⭐ If you find this project useful, consider starring
the repository.

# 🚀 AskFlow — Full Stack Task Manager

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-Programming-239120?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Project Overview

**AskFlow** is a full-stack task management application
based on ASP.NET Core, React, TypeScript, and PostgreSQL.

The application provides an authenticated environment
for managing daily tasks, tracking completion status,
and organizing personal workflows through a responsive
web interface.

This portfolio project explores full-stack application
architecture, RESTful API development, authentication,
relational database integration, containerization,
and continuous integration practices.

---

## ✨ Key Features

- 🔐 User registration and JWT-based authentication
- 🔑 Password hashing using BCrypt
- 📝 Create, update, complete, and delete tasks
- 👤 User-specific task management
- 🌐 RESTful API architecture
- 🗄️ PostgreSQL database integration
- ⚛️ Responsive React user interface
- 🔄 API integration using React Query
- 📚 Swagger API documentation
- 🐳 Docker-based application setup
- ⚙️ Automated CI workflows using GitHub Actions

---

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|-------------|
| Backend | C#, .NET 8, ASP.NET Core Web API |
| Frontend | React 18, TypeScript, Vite |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | JWT Bearer Authentication, BCrypt |
| Styling | Tailwind CSS |
| State & API Management | React Query |
| API Documentation | Swagger / OpenAPI |
| Containerization | Docker, Docker Compose |
| Continuous Integration | GitHub Actions |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[React + TypeScript Frontend]
    B --> C[ASP.NET Core REST API]
    C --> D[JWT Authentication]
    C --> E[Entity Framework Core]
    E --> F[(PostgreSQL Database)]
```

### Architecture Overview

- **Frontend:** Provides the task dashboard and
  authentication interface.
- **Backend:** Handles API requests, authentication,
  and task management operations.
- **Database:** Stores user accounts and task records.
- **Authentication:** Uses JWT tokens to authorize
  protected API requests.
- **Infrastructure:** Uses Docker Compose to coordinate
  application services.

---

## 📂 Project Structure

```text
AskFlow-Full-Stack-Task-Manager/
│
├── .github/
│   └── workflows/          # Automated CI workflows
│
├── backend/                # ASP.NET Core Web API
│
├── frontend/               # React + TypeScript application
│
├── docker-compose.yml      # Container orchestration
├── .gitignore              # Git exclusions
├── LICENSE                 # MIT License
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure the following tools are installed:

- Git
- Docker and Docker Compose

For local development without Docker:

- .NET 8 SDK
- Node.js and npm
- PostgreSQL

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/pushpakrai/AskFlow-Full-Stack-Task-Manager.git

cd AskFlow-Full-Stack-Task-Manager
```

### 2️⃣ Run Using Docker

Build and start the application services:

```bash
docker compose up --build
```

### 3️⃣ Access the Application

| Service | URL |
|---------|-----|
| Frontend Application | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| Swagger API Documentation | http://localhost:5000/swagger |

To stop the application:

```bash
docker compose down
```

---

## 💻 Run Without Docker

Configure a running PostgreSQL instance, database
connection settings, and JWT settings before starting
the backend.

### Backend Setup

```bash
cd backend

dotnet restore

dotnet run
```

### Frontend Setup

Open a separate terminal:

```bash
cd frontend

npm install

npm run dev
```

Use the local URL displayed in the terminal.

---

## 🔗 REST API Endpoints

### 🔐 Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate and obtain JWT token |

### 📝 Task Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Retrieve authenticated user's tasks |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/{id}` | Update an existing task |
| DELETE | `/api/tasks/{id}` | Delete a task |

Protected endpoints require a valid JWT Bearer token.

```http
Authorization: Bearer <your_access_token>
```

---

## 🔒 Security

The application architecture includes:

- JWT-based authentication
- BCrypt password hashing
- Protected task management endpoints
- User-specific data access
- Authentication-based authorization

For production deployment, configure secure secrets,
HTTPS, and appropriate environment settings. Avoid
committing credentials or sensitive configuration
to the repository.

---

## ⚙️ CI & Containerization

### GitHub Actions

GitHub Actions provides automated workflows for
application build and integration processes.

### Docker

Docker and Docker Compose provide a consistent
environment for running the frontend, backend,
and database services.

---


## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

---

## 📜 License & Acknowledgments


The original project is distributed under the MIT License.
See the [LICENSE](LICENSE) file for copyright and
licensing information.

---

⭐ If you find this project useful, consider starring
the repository.
