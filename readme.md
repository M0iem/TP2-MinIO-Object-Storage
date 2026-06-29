# 🚀 Big Data : Object Storage with MinIO

## 📋 Project Overview

This project is part of a Big Data practical workshop focused on **Object Storage using MinIO**.

The objective is to understand how to deploy and manage an object storage system compatible with the **S3 API**, organize data using logical prefixes (folders), and interact with stored objects programmatically.

The project includes:

- MinIO deployment using Docker
- Object storage management through MinIO Web Interface
- Data organization using prefixes
- Object manipulation using S3 API with Postman

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| MinIO | Object Storage System |
| Docker | Containerization |
| Docker Compose | Environment Management |
| S3 API | Object Storage API |
| Postman | API Testing |

---

# ✅ Prerequisites

Before starting, make sure you have installed:

- Docker
- Docker Compose
- Postman
- A web browser (Chrome, Firefox, etc.)

Check installation:

```bash
docker --version
docker compose version
````
---

# 📂 Project Structure

```
TP2-MinIO-Object-Storage/

│
├── docker-compose.yml
│
├── README.md
│
└── data/
    ├── ventes.csv
    ├── clients.json
    ├── application.log
    ├── produit.txt
    └── document.txt
```

---

# ⚙️ Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/M0iem/TP2-MinIO-Object-Storage.git
```

Move into the project folder:

```bash
cd TP2-MinIO-Object-Storage
```

---

# ▶️ Start MinIO Environment

Launch MinIO using Docker Compose:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

---

# 🌐 Access MinIO Web Interface

Open your browser:

```
http://localhost:9001
```

Login using your MinIO credentials:

```
Username: minioadmin
Password: minioadmin
```

---

# 📦 Part 1 : MinIO Graphical Interface

Using the MinIO Web Console:

1. Create a new bucket
2. Upload files from the `data/` directory
3. Organize objects using logical prefixes:

Example:

```
bucket/

├── ventes/
│   └── ventes.csv
│
├── clients/
│   └── clients.json
│
├── logs/
│   └── application.log
│
└── documents/
    └── document.txt
```

---

# 🔗 Part 2 : S3 API Manipulation with Postman

The project also demonstrates interaction with MinIO using the S3 compatible API.

Operations tested:

* Create buckets
* Upload objects
* Retrieve objects
* Manage stored files

Postman is used to send API requests to the MinIO server.

---

# 🎯 Learning Objectives

Through this project, the following concepts are covered:

✅ Object Storage principles
✅ S3-compatible storage systems
✅ MinIO deployment with Docker
✅ Data organization using prefixes
✅ API-based object manipulation

---

# 🛑 Stop Environment

To stop MinIO containers:

```bash
docker compose down
```

---

# 🔄 Restart Environment

Start again:

```bash
docker compose up -d
```

---

# 👤 Author

Meriem YAFIR

