# Spring Boot AI Chatbot

A full-stack AI chatbot application built with Spring Boot, Spring AI, React, and Docker.

---

## Overview

This project is a full-stack web application that integrates Spring Boot on the backend with a React frontend, powered by the OpenAI API. It is designed as a learning tool for developers who want to explore Spring AI and build intelligent chatbot applications.

## Features

- **AI-Powered Chat**: Ask questions and get intelligent responses powered by OpenAI.
- **Spring Boot Backend**: RESTful API built with Spring Boot and Spring AI.
- **React Frontend**: Clean and responsive UI built with React.
- **Dockerized**: Fully containerized with Docker and Docker Compose for easy setup.

## Tech Stack

- **Backend**: Java 17, Spring Boot, Spring AI, OpenAI API
- **Frontend**: React, HTML5, CSS3, Axios, Nginx
- **DevOps**: Docker, Docker Compose

## Prerequisites

Make sure you have the following installed:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Java 17](https://adoptopenjdk.net/) (for running locally without Docker)
- [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) (for running frontend locally)

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/springboot-react-docker-chatbot.git
cd springboot-react-docker-chatbot
```

### Project Structure

```
springboot-react-docker-chatbot/
├── spring-boot-ai-chatbot/   # Spring Boot backend
├── chatbot-ui/               # React frontend
└── docker-compose.yaml       # Docker Compose configuration
```

### Environment Setup

Create a `.env` file inside the `spring-boot-ai-chatbot/` directory:

```bash
OPENAI_API_KEY=your_openai_api_key
```

### Run with Docker (Recommended)

```bash
docker-compose up --build
```

- Backend: `http://localhost:8080`
- Frontend: `http://localhost:3000`

### Run Locally (Without Docker)

**Backend:**

```bash
cd spring-boot-ai-chatbot/
./mvnw clean install spring-boot:run
```

**Frontend:**

```bash
cd chatbot-ui/
npm install
npm start
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/ai/chat/string?message=your_message` | Returns AI response as plain text |
| POST | `/ai/chat` | Returns AI response for a JSON body |

POST body example:

```json
{
  "message": "Explain how to use OpenAI with Spring Boot"
}
```

## Customization

- **Frontend**: Edit components in `chatbot-ui/src/`. Update styling in `Chatbot.css`.
- **Backend**: Modify controllers/services in `spring-boot-ai-chatbot/src/main/java/`. Update config in `application.yaml`.

## Deployment

**Docker (Local):**

```bash
docker-compose build
docker-compose up
```

**Manual:**

- Backend: Build the JAR and deploy to any server (AWS EC2, Heroku, etc.).
- Frontend: Run `npm run build` and serve the output with Nginx or Apache.

## License

This project is licensed under the MIT License.
