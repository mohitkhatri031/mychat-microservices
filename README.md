# MyChat: Microservices-Based Scalable Real-Time Communication Platform

MyChat is a modern real-time communication platform built using a microservices architecture, designed to provide seamless messaging and scalable communication. It leverages Next.js and TypeScript for the frontend, Node.js-based backend services, Socket.IO for real-time communication, RabbitMQ for asynchronous event-driven messaging, Redis for fast data access, and AWS for cloud deployment.

The application follows a modular architecture with independently organized backend services for chat, user management, and email functionality.

## 🚀 Key Features

- **Microservices Architecture:** Modular backend architecture with separate Chat, User, and Mail services.
- **Real-Time Communication:** Instant bidirectional messaging using Socket.IO.
- **Event-Driven Architecture:** Asynchronous inter-service communication using RabbitMQ.
- **Redis Integration:** In-memory caching and fast data access.
- **Modern Frontend:** Built using Next.js, React, and TypeScript.
- **Socket Context Management:** Centralized real-time socket connection management.
- **Scalable Backend:** Independent service organization for better modularity and maintainability.
- **Cloud Deployment:** AWS-based deployment infrastructure.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React.js, TypeScript |
| Backend | Node.js |
| Real-Time Communication | Socket.IO |
| Message Broker | RabbitMQ |
| Caching | Redis |
| Architecture | Microservices |
| Database | MongoDB |
| Cloud | AWS |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

MyChat follows a microservices-based architecture where backend responsibilities are separated into dedicated services.

### Backend Services

- **Chat Service:** Handles chat-related operations and messaging functionality.
- **User Service:** Responsible for user-related operations.
- **Mail Service:** Handles email-related functionality.

### Frontend Architecture

The frontend is developed using Next.js and TypeScript.

- **App:** Application routes and pages.
- **Components:** Reusable UI components.
- **Context:** Centralized application and socket state management.
- **AppContext:** Manages shared application state.
- **SocketContext:** Manages real-time socket communication.

## 📁 Project Structure

```text
MyChat/
│
├── backend/
│   ├── chat/                 # Chat microservice
│   ├── mail/                 # Mail microservice
│   └── user/                 # User microservice
│
├── frontend/
│   ├── public/               # Static assets
│   │
│   ├── src/
│   │   ├── app/              # Next.js application routes
│   │   ├── components/       # Reusable UI components
│   │   │
│   │   └── context/
│   │       ├── AppContext.tsx
│   │       └── SocketContext.tsx
│   │
│   ├── .gitignore
│   ├── eslint.config.mjs
│   ├── next-env.d.ts
│   ├── next.config.ts
│   ├── package.json
│   ├── postcss.config.mjs
│   └── tsconfig.json
│
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB
- Redis
- RabbitMQ
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/mohitkhatri031/mychat-microservices.git
```

### 2. Navigate to the Project

```bash
cd mychat-microservices
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Configure Environment Variables

Create the required `.env` files for the frontend and individual backend services.

Example configuration:

```env
MONGO_URI=your_mongodb_connection_string
REDIS_URL=redis://localhost:6379
RABBITMQ_URL=amqp://localhost:5672
JWT_SECRET=your_jwt_secret
```

Add the required environment variables for each service according to its implementation.

### 5. Start the Frontend

```bash
cd frontend
npm run dev
```

Open your browser and visit:

```text
http://localhost:3000
```

### 6. Start Backend Services

Navigate to each backend service directory, install its dependencies, configure its environment variables, and run its development script.

```bash
cd backend/chat
npm install
npm run dev
```

Repeat the process for the `user` and `mail` services using their respective scripts.

*Note: Actual startup commands depend on the package scripts defined in each service.*

## 🔄 System Workflow

1. Users interact with the Next.js frontend.
2. Frontend communicates with backend services through APIs.
3. Socket.IO enables real-time messaging between connected clients.
4. RabbitMQ facilitates asynchronous communication between backend services.
5. Redis provides fast in-memory data access.
6. MongoDB handles persistent application data.
7. Individual microservices manage their respective responsibilities.

## ☁️ Deployment

MyChat is designed for cloud deployment using AWS infrastructure.

Deployment configuration can include:

- AWS EC2 for application hosting.
- Environment-based configuration.
- Cloud-hosted database and messaging services.
- Independent backend service deployment.

## 🔮 Future Enhancements

- Group messaging and group management.
- Online/offline user presence.
- Message delivery and read receipts.
- Media and file sharing.
- Push notifications.
- Message search and filtering.
- Horizontal scaling and load balancing.
- Centralized logging and monitoring.

## 👨‍💻 Author

**Mohit Khatri**

GitHub: [@mohitkhatri031](https://github.com/mohitkhatri031)

## ⭐ Support

If you find this project interesting, consider giving it a ⭐ on GitHub!

**MyChat – Real-Time Communication, Built to Scale.**
