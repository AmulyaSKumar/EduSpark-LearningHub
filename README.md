# EDUSPARK - AI-Powered Project Management Platform

EDUSPARK is a full-stack web application that combines project management capabilities with AI-powered mentoring through the Groq API. The platform features a modern blue-white theme with minimalist design.

## 🚀 Quick Start

### One-Command Setup

```bash
# Clone the repository
git clone <repository-url>
cd eduspark-platform

# Start development environment (installs dependencies and starts servers)
npm run setup
```

This will:
1. Install Python dependencies for the backend
2. Install Node.js dependencies for the frontend  
3. Create environment files with default values
4. Start both backend (port 5000) and frontend (port 3000) servers

### Manual Setup

```bash
# Install all dependencies
npm run install:all

# Start development servers
npm run dev
```

## Project Structure

```
eduspark/
├── backend/                 # Flask backend application
│   ├── app/                # Application package
│   │   ├── auth/           # Authentication blueprint
│   │   ├── projects/       # Projects blueprint
│   │   ├── files/          # File management blueprint
│   │   ├── mentoring/      # AI mentoring blueprint
│   │   └── __init__.py     # App factory
│   ├── requirements.txt    # Python dependencies
│   ├── .env.example       # Environment variables template
│   └── run.py             # Application entry point
├── frontend/               # React frontend application
│   ├── src/               # Source code
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API services
│   │   ├── types/         # TypeScript types
│   │   └── utils/         # Utility functions
│   ├── package.json       # Node.js dependencies
│   ├── vite.config.ts     # Vite configuration
│   ├── tailwind.config.js # Tailwind CSS configuration
│   └── .env.example       # Environment variables template
└── README.md              # This file
```

## Technology Stack

### Backend
- **Flask** - Python web framework
- **MongoDB** - Document database
- **PyMongo** - MongoDB driver for Python
- **JWT** - JSON Web Tokens for authentication
- **Flask-CORS** - Cross-Origin Resource Sharing
- **Groq API** - AI mentoring capabilities

### Frontend
- **React 18** - UI library with TypeScript
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **React Query** - Data fetching and caching
- **Axios** - HTTP client

## Getting Started

### Prerequisites
- Python 3.8+
- Node.js 16+
- MongoDB 4.4+
- Git

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd eduspark-platform
   ```

2. **Backend Setup:**
   ```bash
   cd backend

   # Create virtual environment
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate

   # Install dependencies
   pip install -r requirements.txt

   # Copy environment variables
   cp .env.example .env

   # Edit .env file with your actual values
   # IMPORTANT: Never commit .env file to version control
   ```

3. **Frontend Setup:**
   ```bash
   cd ../frontend

   # Install dependencies
   npm install

   # Copy environment variables
   cp .env.example .env

   # Edit .env file with your actual values
   # IMPORTANT: Never commit .env file to version control
   ```

4. **MongoDB Setup:**
   - Install MongoDB locally or use MongoDB Atlas
   - Create a database named `eduspark`
   - Update `MONGO_URI` in `backend/.env`

5. **Environment Configuration:**

   **Backend (.env):**
   ```bash
   SECRET_KEY=your-unique-secret-key-here
   FLASK_DEBUG=True
   FLASK_PORT=5000
   MONGO_URI=mongodb://localhost:27017/eduspark
   JWT_SECRET_KEY=your-jwt-secret-key-here
   GROQ_API_KEY=your-groq-api-key-here
   UPLOAD_FOLDER=uploads
   MAX_CONTENT_LENGTH=16777216
   ```

   **Frontend (.env):**
   ```bash
   VITE_API_BASE_URL=http://localhost:5000
   VITE_APP_NAME=EDUSPARK
   VITE_APP_VERSION=1.0.0
   VITE_DEV_MODE=true
   ```

### Running the Application

1. **Start Backend:**
   ```bash
   cd backend
   # Activate virtual environment if not already activated
   # Windows: venv\Scripts\activate
   # macOS/Linux: source venv/bin/activate

   python run.py
   ```
   Backend will be available at: `http://localhost:5000`

2. **Start Frontend (in a new terminal):**
   ```bash
   cd frontend
   npm run dev
   ```
   Frontend will be available at: `http://localhost:3000`

3. **Access the Application:**
   - Open your browser and go to `http://localhost:3000`
   - Register a new account or login
   - Start using the platform!

### Development Workflow

- **Backend:** Uses Flask with Blueprint architecture
- **Frontend:** React 18 with TypeScript and Vite
- **Database:** MongoDB with PyMongo driver
- **AI:** Grok API integration for mentoring
- **Styling:** Tailwind CSS with custom theme

### Security Notes

- **Never commit API keys or secrets to version control**
- **Always use the provided .env.example files as templates**
- **Keep your .env files secure and never share them**
- **The .gitignore files are configured to exclude sensitive files**

### Project Structure & Security

```
eduspark/
├── .gitignore              # Root gitignore (excludes sensitive files)
├── backend/
│   ├── .gitignore         # Backend-specific exclusions
│   ├── .env.example       # Backend environment template
│   └── .env               # Your actual environment (NOT committed)
├── frontend/
│   ├── .gitignore         # Frontend-specific exclusions
│   ├── .env.example       # Frontend environment template
│   └── .env               # Your actual environment (NOT committed)
└── README.md
```

### Troubleshooting

**Backend Issues:**
- Ensure MongoDB is running
- Check that all environment variables are set
- Verify Python virtual environment is activated

**Frontend Issues:**
- Ensure backend is running on port 5000
- Check VITE_API_BASE_URL in frontend/.env
- Clear node_modules and reinstall if needed

**AI Mentor Issues:**
- Verify GROQ_API_KEY is set in backend/.env
- Check API key validity and quota

## Development

### Backend Development
- The Flask application uses the Blueprint pattern for modular organization
- Each feature (auth, projects, files, mentoring) has its own blueprint
- MongoDB is used for data persistence
- JWT tokens handle authentication

### Frontend Development
- React components are organized by feature and reusability
- Tailwind CSS provides utility-first styling with a custom blue-white theme
- React Query handles API state management and caching
- TypeScript ensures type safety throughout the application

## API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `GET /auth/profile` - Get user profile
- `PUT /auth/profile` - Update user profile

### Projects
- `GET /projects` - List user projects
- `POST /projects` - Create new project
- `GET /projects/<id>` - Get project details
- `PUT /projects/<id>` - Update project
- `DELETE /projects/<id>` - Delete project

### Files
- `POST /files/upload` - Upload file
- `GET /files/<id>` - Get file details
- `DELETE /files/<id>` - Delete file
- `GET /files/<id>/download` - Download file

### AI Mentoring
- `POST /mentoring/query` - Send mentoring query
- `GET /mentoring/history` - Get conversation history
- `GET /mentoring/conversations/<id>` - Get specific conversation

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](./LICENSE) file for details.
