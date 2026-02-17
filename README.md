# Phase 3 - Hackathon Todo Application with AI Agent

This is **Phase 3** of the Hackathon Todo project - a full-stack todo application with authentication and AI-powered chatbot assistant.

## 🚀 Live Deployment

### Frontend (Vercel)
Deploy on Vercel: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/BinteZain/-Hackathon_2_Phase_3-)

**Direct Link:** After deployment, visit your Vercel URL to access the app (redirects to `/tasks`)

**Repository:** https://github.com/BinteZain/-Hackathon_2_Phase_3-

## 📁 Project Structure

```
hackathon-todo/
├── frontend/              # Next.js Frontend Application
│   ├── src/
│   │   ├── pages/        # Next.js pages
│   │   ├── components/   # React components
│   │   ├── contexts/     # React contexts
│   │   ├── lib/          # Utility libraries
│   │   ├── styles/       # CSS styles
│   │   ├── types/        # TypeScript types
│   │   └── utils/        # Helper functions
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   └── tailwind.config.js
│
├── backend/              # FastAPI Backend Application
│   ├── src/
│   │   ├── main.py      # Main application entry
│   │   ├── models/      # Database models
│   │   ├── schemas/     # Pydantic schemas
│   │   ├── routes/      # API routes
│   │   ├── middleware/  # Custom middleware
│   │   └── database/    # Database configuration
│   ├── requirements.txt
│   └── alembic.ini
│
├── specs/               # Project specifications
├── history/             # Project history
├── docker-compose.yml   # Docker configuration
├── vercel.json          # Vercel deployment config
└── README.md
```

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 13
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **HTTP Client:** Axios
- **Icons:** Heroicons

### Backend
- **Framework:** FastAPI
- **Database:** PostgreSQL / SQLite
- **ORM:** SQLAlchemy
- **Authentication:** Better-Auth
- **Migrations:** Alembic

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- Python 3.11+
- Docker (optional)

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at `http://localhost:3000`

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn src.main:app --reload --port 8000
```

Backend API will be available at `http://localhost:8000/api/v1`

## 🌐 Vercel Deployment

### Frontend Deployment (Vercel) - Step by Step

1. **Push code to GitHub** (already done ✅)

2. **Go to Vercel**: Visit [vercel.com](https://vercel.com) and sign in

3. **Import Repository**:
   - Click "Add New Project"
   - Select "Import Git Repository"
   - Choose: `BinteZain/-Hackathon_2_Phase_3-`

4. **Configure Project**:
   - **Framework Preset:** Next.js
   - **Root Directory:** `frontend`
   - **Build Command:** `npm run build`
   - **Output Directory:** `.next`
   - **Install Command:** `npm install`

5. **Add Environment Variables**:
   ```
   NEXT_PUBLIC_API_URL=https://your-backend-url.herokuapp.com/api/v1
   NEXT_PUBLIC_BETTER_AUTH_SECRET=eLlMDErNeheyQrPK7EbORWfOKjnB6HoT
   NEXT_PUBLIC_OPENAI_DOMAIN_KEY=your-openai-key
   ```

6. **Deploy**: Click "Deploy"

7. **Access App**: Once deployed, visit your Vercel URL
   - Homepage redirects to `/tasks`
   - Login at `/login`
   - Chat with AI at `/chat`

### Backend Deployment

For backend deployment, you can use:
- **Railway**: https://railway.app
- **Render**: https://render.com
- **Heroku**: https://heroku.com

After deploying backend, update `NEXT_PUBLIC_API_URL` in Vercel with your backend URL.

## 📝 Features

- ✅ User Authentication (Login/Register)
- ✅ Task CRUD Operations
- ✅ Task Status Toggle
- ✅ User-specific Tasks
- ✅ Responsive Design
- ✅ Clean UI with Tailwind CSS

## 🔑 Default Test Users

- **Email:** admin@example.com | **Password:** admin123
- **Email:** user1@example.com | **Password:** user123
- **Email:** user2@example.com | **Password:** user123

## 📦 Environment Variables

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

### Backend (.env)
```
DATABASE_URL=postgresql://user:password@localhost:5432/todoapp
BETTER_AUTH_SECRET=your-secret-key-here
```

## 🤝 Contributing

This is a hackathon project for Phase 3.

## 📄 License

MIT License

---

**Phase 3 - Hackathon Project with AI Agent**
