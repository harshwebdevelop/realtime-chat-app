# Real-Time Chat Application

A real-time chat application built with **Spring Boot** and **WebSocket (STOMP over SockJS)**, allowing multiple users to send and receive messages instantly without refreshing the page.

🔗 **Live Demo:** _[add your deployed link here once hosted]_

## 📸 Preview

_[Add a screenshot or short GIF of the chat app in action here]_

## ✨ Features

- Real-time bidirectional messaging using WebSocket
- Multiple users can join and chat simultaneously
- Instant message broadcast to all connected clients
- Simple, responsive UI built with Bootstrap
- Lightweight in-memory message broker (Spring's `SimpleBroker`)

## 🛠️ Tech Stack

**Backend**
- Java
- Spring Boot
- Spring WebSocket (STOMP messaging protocol)

**Frontend**
- HTML, CSS, JavaScript
- Bootstrap 5
- SockJS (WebSocket fallback support)
- STOMP.js (WebSocket client)

## 🏗️ Architecture

The app uses the **STOMP messaging protocol over WebSocket** for real-time communication:

1. Client connects to the `/chat` WebSocket endpoint (with SockJS fallback for older browsers)
2. Client subscribes to the `/topic/messages` destination to receive broadcast messages
3. When a user sends a message, the client publishes it to `/app/sendMessage`
4. The server (`ChatController`) receives the message via `@MessageMapping("/sendMessage")`
5. The server broadcasts the message to all subscribers via `@SendTo("/topic/messages")`
6. All connected clients receive the message instantly and render it in the chat window

```
Client A ──publish──▶ /app/sendMessage ──▶ ChatController ──▶ /topic/messages ──broadcast──▶ Client A, B, C...
```

## 📂 Project Structure

```
src/main/java/com/chat/app/
├── AppApplication.java        # Spring Boot entry point
├── config/
│   └── WebSocketConfig.java   # WebSocket & STOMP broker configuration
├── controller/
│   └── ChatController.java    # Handles incoming/outgoing chat messages
└── model/
    └── ChatMessage.java       # Chat message data model

src/main/resources/templates/
└── chat.html                  # Frontend chat UI + WebSocket client logic
```

## 🚀 Getting Started

### Prerequisites
- Java 17+
- Maven

### Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/harshwebdevelop/realtime-chat-app.git
   cd realtime-chat-app
   ```

2. Run the application
   ```bash
   ./mvnw spring-boot:run
   ```
   (Windows: `mvnw.cmd spring-boot:run`)

3. Open your browser and go to:
   ```
   http://localhost:8080/chat
   ```

4. Open the same URL in multiple browser tabs/windows to simulate multiple users chatting in real time.

## 💡 What I Learned

- Implementing real-time communication using WebSocket and the STOMP messaging protocol
- Configuring a message broker in Spring Boot (`@EnableWebSocketMessageBroker`)
- Handling publish/subscribe messaging patterns between client and server
- Debugging WebSocket frames and STOMP client/server communication

## 📄 License

This project is open source and available for learning purposes.

---

⭐ If you found this project useful, consider giving it a star on GitHub!
