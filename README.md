## 🚀 About Agentora

Agentora is a full-stack AI application designed to provide users with a more intelligent and structured way to interact with AI.

Instead of treating every request the same way, Agentora intelligently determines how a request should be handled. Simple questions can receive direct responses, while complex tasks can be processed through a specialized multi-agent workflow involving planning, analysis, research, and final response generation.

The application is built with **React and Tailwind CSS** on the frontend and **Python with FastAPI** on the backend. **Firebase Authentication** handles secure user authentication, while **Firebase ID tokens** are verified by the FastAPI backend to protect authenticated API endpoints. **Cloud Firestore** is used to store user profiles, conversations, messages, and agent activity data.

The AI workflow is powered by **OpenAI GPT models**, with specialized agents working together when a task requires deeper processing. The result is a full-stack AI platform that combines a modern web interface, secure authentication, persistent data storage, and an intelligent multi-agent architecture.

### 🛠️ Tech Stack

* **Frontend:** React, Tailwind CSS
* **Backend:** Python, FastAPI
* **Authentication:** Firebase Authentication
* **Database:** Cloud Firestore
* **AI:** OpenAI GPT Models
* **API Communication:** Axios
* **Architecture:** Multi-Agent AI Workflow

## 🏠 Landing Page

A welcoming introduction to Agentora, designed to clearly communicate the platform's purpose and guide users into an intelligent AI-powered experience.

<img width="1366" height="768" alt="Screenshot (80)" src="https://github.com/user-attachments/assets/ed09e3f1-65b4-436c-8978-30397a6da414" />


## 🔐 Secure Authentication

Agentora uses **Firebase Authentication** to provide a secure and reliable user authentication system. Users can create an account and securely log in using their credentials.

After authentication, Firebase generates an **ID token**, which is securely sent with API requests to the **FastAPI backend**. The backend verifies this token using the **Firebase Admin SDK** before allowing access to protected resources.

This ensures that user data and application features are protected through a secure authentication flow between the React frontend, Firebase Authentication, and the FastAPI backend.

<img width="1366" height="768" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/acb1b2f5-472d-4c2b-b6e5-a8c9bc7813a4" />
<img width="1366" height="768" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/49d7eda5-0453-4a31-bb00-1baa43abdd79" />
<img width="1366" height="768" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/7c1626c6-c8e0-49d2-956b-1d70d4b0144a" />

## 📊 Dashboard

The Agentora dashboard serves as the central workspace for managing AI conversations and exploring the platform's intelligent features. From the dashboard, users can access their chats, review previous conversations, and explore the activity of the AI agents involved in processing their requests.

<img width="1366" height="768" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/92430143-fbcf-4459-8ecc-da5392c4cd46" />

<img width="1366" height="768" alt="Screenshot (60)" src="https://github.com/user-attachments/assets/99bdb1e7-ec3f-423b-8c68-e68a69297e8a" />

### 🏠 Home

The home screen provides a simple overview of the Agentora workspace and gives users quick access to the main features of the application.

### 💬 AI Chat

The chat screen is the primary interface for interacting with Agentora. Users can ask questions, start conversations, and receive intelligent responses through a clean and responsive chat experience.

Agentora intelligently handles different types of requests. Simple questions can receive direct answers, while more complex tasks can be processed through the multi-agent workflow.

<img width="1366" height="768" alt="Screenshot (60)" src="https://github.com/user-attachments/assets/ca6bacc4-43a8-4efc-a3ca-5cbd447ece4d" />
<img width="1366" height="768" alt="Screenshot (61)" src="https://github.com/user-attachments/assets/2e84c1f5-6300-449e-b8d8-75f8a0da7ee4" />
<img width="1366" height="768" alt="Screenshot (62)" src="https://github.com/user-attachments/assets/c90a57a5-5bae-4384-967a-8dbb3deba7af" />
<img width="1366" height="768" alt="Screenshot (63)" src="https://github.com/user-attachments/assets/4af1dfbc-3fff-4bfb-9be4-695aedce3db9" />
<img width="1366" height="768" alt="Screenshot (64)" src="https://github.com/user-attachments/assets/d555640f-97df-48fc-ad4e-d512b1a71011" />
<img width="1366" height="768" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/6cde3194-6a16-484b-92d1-e1e14a2efa4f" />

### 🤖 Agent Activity

The Agent Activity screen provides transparency into Agentora's multi-agent workflow. Users can explore how specialized agents collaborate to process complex requests and produce the final response.

Depending on the task, the workflow can involve specialized agents such as:

* 🧭 **Planner Agent** — Breaks down complex tasks into structured steps.
  
<img width="1366" height="768" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/69abeac5-8a19-4b70-b366-545eab4ad3dd" />
<img width="1366" height="768" alt="Screenshot (66)" src="https://github.com/user-attachments/assets/dbeb6720-3c6a-4a7d-a27a-82647a9e3dc4" />

* 🔍 **Analyzer Agent** — Examines the task and identifies important requirements.

<img width="1366" height="768" alt="Screenshot (67)" src="https://github.com/user-attachments/assets/78814f58-9785-4ca1-b09f-898fa90f1824" />

* 🌐 **Research Agent** — Gathers and organizes relevant information when research is needed.

<img width="1366" height="768" alt="Screenshot (68)" src="https://github.com/user-attachments/assets/9f11e322-f148-4779-bf8e-97eb86d63f14" />

* ✨ **Final Agent** — Combines the results and generates the final response.

This feature allows users to understand the reasoning workflow behind complex tasks instead of only seeing the final answer.


## 👤 User Profile

Agentora includes a dedicated profile section where users can view and manage their personal information.

### 👁️ View Profile

Users can view their saved profile information in a clean and organized interface, making it easy to access their account details within the application.

### ✏️ Edit Profile

Users can update their personal information whenever needed. Profile changes are securely sent to the FastAPI backend and stored in the database, allowing the information to remain synchronized with the user's account.

The profile system is connected to the authenticated user's unique Firebase identity, ensuring that each user's data is securely associated with their own account.

<img width="1366" height="768" alt="Screenshot (57)" src="https://github.com/user-attachments/assets/d62ca245-a0be-4551-917e-55a6158fc2df" />







