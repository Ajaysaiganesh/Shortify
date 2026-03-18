# Shortify — URL Shortener

A full-stack URL shortener built with the MERN stack. Convert long URLs into clean, shareable short links with QR code generation and click tracking.

## Live Demo
🔗 [shortify-frontend-rufw.onrender.com](https://shortify-frontend-rufw.onrender.com)

## Features
- 🔗 Shorten any long URL instantly
- 📋 One-click copy to clipboard
- 📊 Click tracking counter
- 📷 QR code generation & download
- 🕓 Recent links history
- 🔀 Custom slug support
- 📱 Fully responsive UI

## Tech Stack

**Frontend**
- React.js
- Tailwind CSS + DaisyUI
- Axios
- qrcode (QR generation)

**Backend**
- Node.js
- Express.js
- MongoDB + Mongoose
- nanoid (short ID generation)

**Deployment**
- Frontend → Render (Static Site)
- Backend → Render (Web Service)
- Database → MongoDB Atlas

## Project Structure
```
Shortify/
├── frontend/
│   ├── src/
│   │   └── App.jsx
│   ├── index.html
│   └── package.json
├── backend/
│   ├── models/
│   │   └── Url.js
│   ├── routes/
│   │   └── url.js
│   ├── server.js
│   └── package.json
└── README.md
```

## Getting Started Locally

**Clone the repo**
```bash
git clone https://github.com/your-username/shortify.git
cd shortify
```

**Setup Backend**
```bash
cd backend
npm install
```

Create a `.env` file in the backend folder:
```
MONGO_URI=your_mongodb_connection_string
BASE_URL=http://localhost:5000
PORT=5000
FRONTEND_URL=http://localhost:5173
```
```bash
node server.js
```

**Setup Frontend**
```bash
cd frontend
npm install
```

Create a `.env` file in the frontend folder:
```
VITE_BACKEND_URL=http://localhost:5000
```
```bash
npm run dev
```

## How It Works
1. User pastes a long URL into the input
2. Backend validates the URL and generates a unique 7-character ID using `nanoid`
3. The ID and original URL are saved to MongoDB
4. User gets a short link like `https://your-domain.com/aB3xK9p`
5. When someone visits the short link, the backend looks up the ID and redirects to the original URL

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MONGO_URI` | MongoDB Atlas connection string |
| `BASE_URL` | Backend deployed URL |
| `PORT` | Port for backend server |
| `FRONTEND_URL` | Frontend deployed URL (for CORS) |
| `VITE_BACKEND_URL` | Backend URL used by React |

## Author
**Your Name**
- GitHub: [@Ajaysaiganesh](https://github.com/Ajaysaiganesh)
