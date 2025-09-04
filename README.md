# 🚀 Multi-Container Docker Compose App (Frontend + Backend)

This project demonstrates a **Multi-Container Docker Compose Setup** running on an **AWS EC2 Ubuntu Server**.  
It includes a static **Frontend (Nginx)** and a **Backend (Flask API)**, both running in separate containers.

---

## 🛠️ Tech Stack
| Component          | Description                            |
|--------------------|----------------------------------------|
| **AWS EC2**        | Ubuntu 20.04 server hosting containers |
| **Docker**         | Containerization platform              |
| **Docker Compose** | Multi-container orchestration          |
| **Nginx**          | Frontend static file server            |
| **Flask**          | Simple Python backend API              |

---

## 📂 Project Structure
```plaintext
multi-container-app/
├── docker-compose.yml
├── frontend/
│   ├── Dockerfile
│   └── index.html
└── backend/
    ├── Dockerfile
    └── app.py

⚙️ Setup Instructions
1️⃣  Launch AWS EC2 Instance
	Launch an EC2 Ubuntu instance.
	Open ports 22, 80, and 5000 in the security group.

2️⃣  Install Docker & Docker Compose
	sudo apt update
	sudo apt install docker.io docker-compose -y
	sudo systemctl enable docker
	sudo systemctl start docker

3️⃣  Clone Repository
	git clone https://github.com/<username>/multi-container-app.git
	cd multi-container-app

4️⃣  Build and Start Containers
	docker-compose up -d --build

Check containers:
	docker ps

5️⃣  Access the App
	| URL                        | Description             |
	| -------------------------- | ----------------------- |
	| `http://<EC2-IP>/`         | Frontend (Nginx static) |
	| `http://<EC2-IP>:5000/api` | Backend API (Flask app) |

🧩 docker-compose.yml
version: "3.8"
services:
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"


