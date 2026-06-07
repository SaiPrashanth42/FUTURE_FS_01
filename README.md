# 🚀 TUMATI SAI PRASHANTH — Developer Portfolio

A full-stack personal portfolio website built with **HTML / CSS / JavaScript** on the frontend and **Node.js + Express + MongoDB** on the backend. Projects are loaded dynamically from a database, and a working contact form saves messages directly to MongoDB.

---

## 📁 Project Structure

```
portfolio/
├── index.html        # Frontend — all UI, styles, and scripts
├── server.js         # Backend — Express API (projects + contact form)
├── package.json      # Node.js dependencies
├── .env              # Environment variables (not committed to git)
└── README.md
```

---

## ✨ Features

### Frontend (`index.html`)
- Responsive single-page layout with smooth scroll navigation
- Mobile hamburger menu for small screens
- **Dynamic project cards** — fetched live from `GET /api/projects`
- **Graceful fallback** — shows static projects if the API is unreachable
- **Contact form** with client-side field validation and server-side submission via `POST /api/contact`
- Success / error feedback messages after form submission
- Scroll-based active nav link highlighting
- Fade-in animations using Intersection Observer
- XSS-safe rendering — all API data is sanitised before injection

### Backend (`server.js`)
- **Projects API** — full CRUD (Create, Read, Update, Delete) for portfolio projects
- **Contact API** — saves visitor messages to MongoDB with email validation
- MongoDB connected via Mongoose ODM
- CORS enabled for cross-origin frontend access
- Static file serving from `/public` folder (optional)
- Health check endpoint at `/api/health`

---

## 🛠️ Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Frontend  | HTML5, CSS3, Vanilla JavaScript   |
| Backend   | Node.js, Express.js               |
| Database  | MongoDB Atlas, Mongoose ODM       |
| Fonts     | Google Fonts (Syne + DM Mono)     |
| Hosting   | Vercel / Netlify (frontend), Render / Heroku (backend) |

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- A [MongoDB Atlas](https://www.mongodb.com/atlas) account (free tier works)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/portfolio.git
cd portfolio
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a `.env` file in the root of the project:

```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/portfolio?retryWrites=true&w=majority
PORT=5000
```

Replace the `MONGO_URI` value with your actual MongoDB Atlas connection string.

### 4. Start the Server

```bash
# Development (auto-restarts on file changes)
npx nodemon server.js

# Or standard Node
node server.js
```

The server starts on **http://localhost:5000**

### 5. Open the Frontend

Open `index.html` directly in your browser, or serve it:

```bash
# Using VS Code Live Server extension (recommended)
# Or via npx:
npx serve .
```

The frontend auto-detects `localhost` and points API calls to `http://localhost:5000`.

---

## 📡 API Reference

### Projects

| Method | Endpoint              | Description              |
|--------|-----------------------|--------------------------|
| GET    | `/api/projects`       | Get all projects         |
| GET    | `/api/projects/:id`   | Get a single project     |
| POST   | `/api/projects`       | Create a new project     |
| PUT    | `/api/projects/:id`   | Update a project         |
| DELETE | `/api/projects/:id`   | Delete a project         |

**Example — Create a Project:**

```bash
curl -X POST http://localhost:5000/api/projects \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My Awesome App",
    "description": "A full-stack web application.",
    "stack": ["React", "Node.js", "MongoDB"],
    "githubUrl": "https://github.com/your-username/awesome-app",
    "liveUrl": "https://awesome-app.vercel.app",
    "featured": true
  }'
```

**Project Schema:**

```json
{
  "title":       "string (required)",
  "description": "string (required)",
  "stack":       ["array", "of", "strings"],
  "githubUrl":   "string (URL)",
  "liveUrl":     "string (URL)",
  "featured":    "boolean (default: false)",
  "createdAt":   "Date (auto)"
}
```

---

### Contact Form

| Method | Endpoint        | Description                    |
|--------|-----------------|--------------------------------|
| POST   | `/api/contact`  | Submit a contact message       |
| GET    | `/api/contact`  | View all messages (admin use)  |

**Example — Submit a Message:**

```bash
curl -X POST http://localhost:5000/api/contact \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "message": "I'd love to collaborate on a project!"
  }'
```

**Contact Schema:**

```json
{
  "name":      "string (required)",
  "email":     "string (required, validated)",
  "message":   "string (required)",
  "createdAt": "Date (auto)"
}
```

---

### Health Check

```bash
GET /api/health
# → { "status": "OK", "time": "2026-06-07T10:00:00.000Z" }
```

---

## 🚢 Deployment

### Frontend — Vercel or Netlify

1. Push `index.html` to a GitHub repository.
2. Connect the repo to [Vercel](https://vercel.com) or [Netlify](https://netlify.com).
3. Update the `API_BASE` variable in `index.html` to your deployed backend URL:

```javascript
// In index.html (bottom <script> block)
const API_BASE = window.location.hostname === 'localhost'
  ? 'http://localhost:5000'
  : 'https://your-backend.onrender.com'; // ← update this
```

### Backend — Render (Free Tier)

1. Push the project to GitHub.
2. Create a new **Web Service** on [Render](https://render.com).
3. Set the build command to `npm install` and start command to `node server.js`.
4. Add your `MONGO_URI` and `PORT` under **Environment Variables** in the Render dashboard.

---

## 🔒 Environment Variables

| Variable    | Description                          | Example                                      |
|-------------|--------------------------------------|----------------------------------------------|
| `MONGO_URI` | MongoDB Atlas connection string      | `mongodb+srv://user:pass@cluster0.xxx.net/…` |
| `PORT`      | Port for the Express server          | `5000`                                       |

> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

```bash
# .gitignore
node_modules/
.env
```

---

## 📬 Contact

**TUMATI SAI PRASHANTH**
- 📧 [prashanthtumati42@gmail.com](mailto:prashanthtumati42@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/tumati-sai-prasanth)

---

© 2026 TUMATI SAI PRASHANTH. Built with Node.js · Express · MongoDB · Vanilla JS.
