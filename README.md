# 🤖 AI Chat Assistant (Spring AI + Groq)

<p align="center">
  <b>AI-powered conversational backend built with Spring Boot and Groq LLMs</b><br/>
  Built with Spring AI • Clean Architecture • Production-Ready Design
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=500&size=22&pause=1200&color=2563EB&center=true&vCenter=true&width=900&lines=Spring+Boot+AI+Chat+Assistant;Powered+by+Spring+AI+and+Groq;Llama+3.3+70B+Integration;Modern+Java+Backend+Application;Designed+and+Developed+by+Shubham+Raut" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_AI-LLM-blue?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Groq-LLaMA_3.3-purple?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/REST_API-AI_Service-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## 📌 Overview

**AI Chat Assistant** is a conversational AI backend service built using **Spring Boot**, **Spring AI**, and **Groq's LLaMA 3.3 model**.

The project demonstrates how modern Java applications can integrate Large Language Models through a clean, scalable, and production-ready architecture. It provides a lightweight foundation for building AI-powered assistants, customer support solutions, internal productivity tools, and conversational business applications.

---

## 🧠 How It Works

```text
Client Request → REST Controller → Service Layer → Spring AI → Groq (LLaMA 3.3) → AI Response
```

1. The client sends a query to the API.
2. Spring Boot receives and processes the request.
3. Spring AI communicates with Groq's API.
4. LLaMA 3.3 generates a contextual response.
5. The generated answer is returned to the client.

---

## 🏗️ System Architecture

```mermaid
flowchart LR

Client["Client Application"]
    --> Controller["REST Controller"]

Controller
    --> Service["Chat Service"]

Service
    --> SpringAI["Spring AI ChatClient"]

SpringAI
    --> Groq["Groq API"]

Groq
    --> Llama["LLaMA 3.3 70B"]
```

---

## 🤖 Application Preview

<p align="center">
  <img src="https://img.shields.io/badge/Feature-AI_Chat_Interface-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Spring_AI-Integrated-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Groq-Powered-purple?style=for-the-badge" />
</p>

### Chat Endpoint Testing

<p align="center">
  <a href="./images/Output1.png">
    <img src="./images/Output1.png" alt="Chat Endpoint" width="900">
  </a>
</p>

<p align="center">
  <sub>Testing conversational requests through the REST API.</sub>
</p>

---

<p align="center">
  <img src="https://img.shields.io/badge/Output-AI_Response-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Model-LLaMA_3.3_70B-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Generated-Response-blue?style=for-the-badge" />
</p>

### Generated AI Response

<p align="center">
  <a href="./images/Output2.png">
    <img src="./images/Output2.png" alt="AI Response" width="900">
  </a>
</p>

<p align="center">
  <sub>Response generated using Spring AI and Groq integration.</sub>
</p>

---

## ✨ Key Features

* Conversational AI responses
* Spring AI ChatClient integration
* Groq LLaMA 3.3 support
* OpenAI-compatible API architecture
* RESTful API design
* Clean controller-service architecture
* Environment-based configuration
* Lightweight and extensible design
* Production-ready backend structure

---

## 🏗️ Project Structure

```bash
ai-chat-assistant/
│
├── src/main/java/
│   ├── controller/
│   │   └── ChatController.java
│   │
│   ├── service/
│   │   └── ChatService.java
│   │
│   └── AiChatAssistantApplication.java
│
├── src/main/resources/
│   └── application.properties
│
├── assets/
│   └── images/
│       ├── chat-endpoint.png
│       └── ai-response.png
│
├── src/test/
│
├── pom.xml
│
├── LICENSE
│
└── README.md
```

---

## ⚙️ Tech Stack

* Java 21
* Spring Boot
* Spring AI
* Groq API
* LLaMA 3.3 70B
* Maven
* RESTful APIs

---

## 📡 API Endpoint

### 🔹 Chat Endpoint

**GET** `/chat?q=Hello`

### Example Request

```bash
curl "http://localhost:8080/chat?q=What is Spring AI?"
```

### Example Response

```json
{
  "response": "Spring AI is a framework that simplifies AI integration within Spring applications."
}
```

---

## ⚙️ Configuration

Configure your application in `application.properties`:

```properties
spring.application.name=ai-chat-assistant

spring.ai.openai.api-key=${GROQ_API_KEY}

spring.ai.openai.base-url=https://api.groq.com/openai

spring.ai.openai.chat.options.model=llama-3.3-70b-versatile

spring.ai.openai.chat.options.temperature=0.7
```

---

## 🚀 Getting Started

### 📥 Clone Repository

```bash
git clone https://github.com/SRCarlo/ai-chat-assistant.git
cd ai-chat-assistant
```

### 🏗️ Build Project

```bash
mvn clean install
```

### ▶️ Run Application

```bash
mvn spring-boot:run
```

### 🌐 Test API

```text
http://localhost:8080/chat?q=Hello
```

---

## 📈 Future Enhancements

* Conversation Memory
* Streaming Responses
* Docker Support
* OpenAPI Documentation
* Authentication & Authorization
* Multi-Model Support

---

## ⚠️ Security Best Practices

* Never expose API keys in source code
* Use environment variables for secrets
* Rotate compromised credentials immediately
* Use secret managers in production environments

---

## 🛡️ License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this software with proper attribution.

---

## 👨‍💻 Author

<div align="center">

### Shubham Raut

Backend Developer | Java | Spring Boot | AI Integrations

<a href="https://github.com/SRCarlo">
<img src="https://img.shields.io/badge/GitHub-SRCarlo-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/shubham-raut-865a21203">
<img src="https://img.shields.io/badge/LinkedIn-Shubham_Raut-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</div>

---

## ⭐ Support

If you found this project helpful:

* ⭐ Star the repository
* 🍴 Fork the project
* 📢 Share it with others

---

<p align="center">
  Built with ❤️ using Spring AI and Groq
</p>
