<div align="center">

# ✨ Gistify

### Research Paper Summarization & Document Question Answering

**Turn lengthy research papers into clear, structured insights with Retrieval-Augmented Generation (RAG).**

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js and Express" />
  <img src="https://img.shields.io/badge/Python-Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Python Flask" />
  <img src="https://img.shields.io/badge/FLAN--T5-Google-orange?style=for-the-badge&logo=huggingface&logoColor=white" alt="Google FLAN-T5" />
</p>
<p>
  <img src="https://img.shields.io/badge/RAG-ChromaDB-6C4AB6?style=for-the-badge" alt="RAG and ChromaDB" />
  <img src="https://img.shields.io/badge/Embeddings-Sentence--Transformers-blue?style=for-the-badge" alt="Sentence Transformers" />
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Storage-Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>


</div>

---

## 📖 Overview

**Gistify** is an AI-powered web application designed to make academic research easier to read, understand, and explore. It allows users to upload research documents, generate structured summaries, and ask follow-up questions about the document.

Gistify combines a **Retrieval-Augmented Generation (RAG)** pipeline with Google's **FLAN-T5** model. Instead of sending an entire document directly to a language model, the application splits the extracted text into smaller chunks, converts them into semantic embeddings, retrieves relevant context, and uses that context to generate summaries and answers.

The application provides three summary styles — **Concise, Analytical, and Comprehensive** — and organizes generated summaries in a personal history for later access.

## 🚀 Features

- 📄 **Document Upload** — Upload supported research documents through the web interface.
- 📝 **Text Input** — Submit text directly for summarization.
- 🧠 **AI-Powered Summarization** — Generate research-paper summaries using Google FLAN-T5 Base.
- 🎯 **Multiple Summary Styles** — Choose Concise, Analytical, or Comprehensive summaries.
- ⚖️ **Structured Insights** — Summaries include key advantages and disadvantages.
- 💬 **Document-Based Q&A** — Ask questions and retrieve answers using relevant passages from the uploaded document.
- 🔎 **Semantic Search** — Retrieve relevant document chunks using Sentence Transformers and ChromaDB.
- 👤 **User Authentication** — Sign up and log in with JWT-based authentication.
- 🕘 **Gist History** — Revisit previously generated summaries.
- ☁️ **Cloud File Storage** — Store uploaded files through Cloudinary integration.
- 🌗 **Theme Support** — Switch the interface theme.

## 🖥️ Application Screenshots

### 1. Gistify Dashboard

The dashboard provides document upload, text input, summary-style selection, and access to recent summaries.

<div align="center">
  <img src="docs/images/dashboard.png" alt="Gistify dashboard with document upload and summary style selection" width="95%" />
</div>

### 2. Generated Summary and Interactive Q&A

The result view displays the generated summary, advantages, disadvantages, and a chat interface for asking document-specific questions.

<div align="center">
  <img src="docs/images/summary-and-qa.png" alt="Gistify generated summary and document question-answering interface" width="95%" />
</div>

## 🏗️ System Architecture

The application is organized into four main parts:

- **Frontend (React):** Handles authentication, document upload, summary display, Q&A, and gist history.
- **Application Backend (Node.js and Express):** Handles authentication, file management, gist workflows, and MongoDB persistence.
- **AI Service (Python and Flask):** Extracts and processes document text, manages the RAG pipeline, and exposes summarization and Q&A endpoints.
- **Data and Retrieval Layer:** MongoDB stores user and summary records, Cloudinary stores uploaded files, and ChromaDB stores document embeddings for semantic retrieval.

<div align="center">
  <img src="docs/images/architecture.png" alt="Gistify architecture showing React frontend, Flask and Express backend, MongoDB, and RAG with FLAN-T5 and ChromaDB" width="95%" />
</div>

## 🧠 How the RAG Pipeline Works

Gistify uses a retrieval-then-generation workflow to ground summaries and answers in the uploaded document.

| Step | Process | Description |
|---|---|---|
| 1 | Document ingestion | The user uploads a document or submits text. |
| 2 | Text extraction | The AI service extracts the document content. |
| 3 | Text cleaning | URLs, extra whitespace, and unwanted text noise are cleaned. |
| 4 | Chunking | The content is divided into chunks of approximately 500 characters. |
| 5 | Embedding | `all-MiniLM-L6-v2` converts each chunk into a semantic vector. |
| 6 | Vector storage | Chunks, embeddings, and document metadata are stored in ChromaDB. |
| 7 | Retrieval | Relevant chunks are retrieved using semantic similarity and cosine distance. |
| 8 | Generation | Retrieved context is passed to Google FLAN-T5 for summarization or Q&A. |
| 9 | Persistence | Summary information and associated metadata are stored in MongoDB. |

### Models Used

| Component | Model / Technology | Purpose |
|---|---|---|
| Text generation | `google/flan-t5-base` | Generates summaries and answers |
| Tokenization | `T5Tokenizer` | Prepares text for FLAN-T5 |
| Text embeddings | `all-MiniLM-L6-v2` | Creates semantic embeddings |
| Vector database | ChromaDB | Stores embeddings and retrieves relevant chunks |

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Styled Components |
| Backend API | Node.js, Express 5 |
| AI Service | Python, Flask |
| Language Model | Google FLAN-T5 Base, Hugging Face Transformers |
| Embeddings | Sentence Transformers, `all-MiniLM-L6-v2` |
| Vector Database | ChromaDB |
| Database | MongoDB, Mongoose, PyMongo |
| File Storage | Cloudinary |
| Document Processing | PyPDF2, Mammoth |
| Authentication | JSON Web Token (JWT), bcrypt |
| UI Libraries | Lucide React, React Icons, React Toastify |
| ML Runtime | PyTorch |

## 📂 Project Structure

```text
Gistify/
├── app.py                         # Flask AI service and RAG pipeline
├── requirements.txt               # Python dependencies
├── Uploads/                       # Local document working directory
│
├── backend/
│   ├── index.js                   # Express server entry point
│   ├── package.json               # Backend dependencies
│   ├── cloudinary/
│   │   └── index.js               # Cloudinary and Multer storage setup
│   ├── middleware/
│   │   └── auth.js                # JWT authentication middleware
│   ├── models/                    # MongoDB/Mongoose models
│   ├── routes/
│   │   ├── authRoutes.js          # Signup and login
│   │   ├── fileRoutes.js          # File operations
│   │   ├── gistRoutes.js          # Gist upload and history
│   │   ├── summaryRoutes.js       # Summary routes
│   │   └── cloudinaryRoutes.js    # Cloudinary operations
│   └── utils/                     # Backend utilities
│
├── client/
│   ├── package.json               # Frontend dependencies
│   ├── vite.config.js             # Vite configuration
│   └── src/
│       ├── api/                   # Axios API configuration
│       ├── assets/                # Static assets
│       ├── components/            # Reusable UI components
│       ├── context/               # Authentication and theme contexts
│       └── pages/                 # Application pages
│
├── docs/
│   └── images/
│       ├── architecture.png
│       ├── dashboard.png
│       └── summary-and-qa.png
│
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Getting Started

Follow these steps to run Gistify locally.

### Prerequisites

Install the following before setting up the project:

- [Node.js and npm](https://nodejs.org/)
- [Python](https://www.python.org/) (compatible with the pinned dependencies)
- [MongoDB](https://www.mongodb.com/) — local instance or MongoDB Atlas
- [Cloudinary account](https://cloudinary.com/)
- Git

> **Hardware note:** The AI service loads FLAN-T5 Base and a Sentence Transformer model. The first launch downloads model weights and may take time. Model inference benefits from sufficient system memory and a compatible NVIDIA GPU.

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

Replace the URL with your GitHub repository URL.

### 2. Configure Environment Variables

Create a `.env` file in the project root for the Python service:

```env
MONGO_URI=mongodb://localhost:27017/gistifyDB
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Create a second `.env` file inside `backend/`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/gistifyDB
JWT_SECRET=your_long_random_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Use your own service credentials and keep local environment files out of version control.

### 3. Set Up the Python AI Service

From the project root:

```bash
python -m venv .venv
```

Activate the environment.

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the Python dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The provided requirements file pins PyTorch to a CUDA 11.8 build. If your machine does not support that configuration, install a PyTorch build compatible with your operating system and hardware before running the service.

### 4. Install Backend Dependencies

```bash
cd backend
npm install
```

### 5. Install Frontend Dependencies

Open another terminal:

```bash
cd client
npm install
```

### 6. Start MongoDB

Start your local MongoDB service, or configure `MONGO_URI` to point to your MongoDB Atlas database.

### 7. Run the Application

Run the following services in separate terminals.

**Terminal 1 — Python AI Service**

From the project root:

```bash
python app.py
```

The Flask service runs on:

```text
http://localhost:5001
```

**Terminal 2 — Node.js / Express Backend**

```bash
cd backend
node index.js
```

The Express backend runs on:

```text
http://localhost:5000
```

**Terminal 3 — React Frontend**

```bash
cd client
npm run dev
```

Open the Vite development URL shown in the terminal (configured for `http://localhost:5173`).

## 🔌 API Reference

### Flask AI Service — Port `5001`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Check AI service status |
| `GET` | `/generate_signed_url` | Generate a signed Cloudinary URL |
| `POST` | `/upload` | Upload and process a document |
| `POST` | `/upload_text` | Process submitted text |
| `POST` | `/summarize` | Generate a document summary |
| `POST` | `/ask` | Answer a question using retrieved document context |

### Express Backend — Port `5000`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/signup` | Register a user |
| `POST` | `/api/auth/login` | Authenticate a user |
| `POST` | `/files/upload` | Upload a file or text and save file metadata |
| `POST` | `/api/gists/upload` | Upload content and create a gist |
| `GET` | `/api/gists/recent` | Retrieve recent gists |
| `GET` | `/api/gists/document/:id` | Retrieve a specific gist |
| `GET` | `/api/gists/history` | Retrieve gist history |

Protected Express routes use a JWT bearer token:

```http
Authorization: Bearer <your_token>
```

## 📊 Performance & Evaluation

The project report documents the following evaluation results:

- A 25-page research document was processed on a system with an **NVIDIA RTX 4060 GPU and Intel Core i9-14650HX processor**.
- Concise summary generation: **20 seconds**.
- Analytical summary generation: **22 seconds**.
- Comprehensive summary generation: **21 seconds**.
- Peer usability feedback recorded an average UI rating of **4.3 / 5**.

These are results reported for the evaluated development setup; actual processing time depends on hardware, document content, and runtime configuration.

## 🧪 Testing

The project report describes functional testing of the main workflows, including:

- User authentication.
- Document upload and processing.
- RAG-based summarization.
- Semantic vector retrieval.
- Document question answering.
- Gist history and retrieval.

The report also describes API checks using Postman and separate black-box and white-box testing approaches.

## 🔮 Future Enhancements

- **Smart Research Library:** Organize papers by topic, domain, and user-defined tags.
- **Downloadable Summaries:** Export summaries as PDF, DOCX, or TXT.
- **Shareable Gists:** Share summaries and related conversations through controlled links.
- **Persistent Chat History:** Save document Q&A conversations for later review.
- **UI/UX Improvements:** Refine loading states, animations, and navigation.

## 📄 License

This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

---

<div align="center">

**Gistify — Read less. Understand more.**

</div>
