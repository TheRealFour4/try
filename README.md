# Solutions Ground - Employee Management System

## Project Overview
A modern, comprehensive HR solution designed to streamline employee management, task tracking, and performance monitoring. Features include role-based dashboards, real-time analytics, and an AI-powered chatbot for instant support.

## Key Features
- 🎯 **Role-Based Access**
  - System Administrator Dashboard
  - CEO Dashboard
  - Manager Dashboard
  - Employee Dashboard

- 👥 **Employee Management**
  - Comprehensive employee profiles
  - Department organization
  - Document management
  - Performance tracking

- ✅ **Task Management**
  - Create and assign tasks
  - Real-time progress tracking
  - Priority management
  - Deadline monitoring

- 📊 **Analytics & Reporting**
  - Performance metrics
  - Department analytics
  - Custom report generation
  - Data visualization

- 🤖 **AI Chatbot Support**
  - Instant query resolution
  - Natural language processing
  - Context-aware responses
  - Training capabilities

## Tech Stack
- **Frontend**: React + Vite
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Chatbot**: Python + TensorFlow
- **Styling**: Modern CSS with CSS Variables

## Project Structure

### Client (`/client`)
```
src/
├── api/          # API clients & services
├── assets/       # Static assets
├── components/   # Reusable components
├── context/      # React context providers
├── pages/        # Page components
├── styles/       # CSS modules
└── ui/           # UI components
```

### Server (`/server`)
```
src/
├── controllers/  # Business logic
├── models/       # Database models
├── routes/       # API routes
└── utils/        # Helper functions
```

### Chatbot (`/chatbot`)
```
├── app.py        # Main chatbot application
├── models.py     # ML model definitions
├── train.py      # Training scripts
└── models/       # Trained model files
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.8+
- MongoDB
- npm or yarn

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   ```

2. **Frontend Setup**
   ```bash
   cd client
   npm install
   npm run dev
   ```
   The frontend will be available at http://localhost:5173

3. **Backend Setup**
   ```bash
   cd server
   npm install
   npm run dev
   ```
   The API server will run on http://localhost:3000

4. **Chatbot Setup**
   ```bash
   cd chatbot
   python -m venv venv
   source venv/bin/activate  # or `venv\Scripts\activate` on Windows
   pip install -r requirements.txt
   python app.py
   ```
   The chatbot service will run on http://localhost:5000

## API Documentation
- Base API URL: `http://localhost:3000/api`
- Detailed API documentation available in Postman collection
- Environment variables in `EMS_API_Environment.json`

## Development Guidelines
- Use ESLint for code linting
- Follow the component structure in `client/src/components`
- Add API endpoints in appropriate route files
- Update documentation when adding features

## Additional Resources
- 📚 `POSTMAN_TESTING_GUIDE.md`: API testing guide
- 📖 `EMPLOYEE_MANAGEMENT_SYSTEM_FUNCTIONS.md`: System functions
- 🗣️ `VOICE_INPUT_FEATURES.md`: Voice features guide
- 🏗️ `PROJECT_STRUCTURE.md`: Detailed architecture

## Contributing
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to the branch
5. Open a Pull Request

## License
This project is licensed under the MIT License.

## Support
For support, please refer to:
- GitHub Issues
- Documentation in `/docs`
- Chatbot help command

---
Built with ❤️ by Dison Methvin for the Solutions Ground Team
