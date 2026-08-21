# Expense Tracker & Budget Planner

A full-stack web application for tracking expenses and managing budgets with visual analytics.

## Features

### Core Features
- ✅ Add, Edit, Delete expenses
- ✅ Categorize expenses
- ✅ Set budget limits per category
- ✅ View spending vs budget
- ✅ Monthly/Weekly/Daily views
- ✅ Expense statistics dashboard

### Enhanced Features
- 📊 Visual charts and graphs
- 📱 Fully responsive design
- 🔔 Budget alert notifications
- 🔍 Search and filter expenses
- 📥 Export reports (CSV/PDF)
- 💾 Data persistence

### Advanced Features
- 👤 User authentication
- 📈 Recurring expenses
- 🎯 Savings goals
- 🌙 Dark/Light theme toggle

## Tech Stack

**Frontend:**
- HTML5 (Semantic markup)
- CSS3 (Responsive design, animations)
- JavaScript (ES6+)
- Chart.js (Data visualization)

**Backend:**
- Python 3.8+
- Flask (Web framework)
- Flask-SQLAlchemy (ORM)
- Flask-JWT-Extended (Authentication)
- Flask-CORS (Cross-origin requests)

**Database:**
- MySQL 8.0+

## Project Structure

```
expense-tracker-budget-planner/
├── frontend/
│   ├── index.html
│   ├── dashboard.html
│   ├── css/
│   │   ├── style.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── app.js
│   │   ├── auth.js
│   │   ├── expense.js
│   │   ├── budget.js
│   │   ├── charts.js
│   │   └── utils.js
│   └── images/
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── expense.py
│   │   └── budget.py
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── expenses.py
│   │   └── budgets.py
│   └── utils/
│       ├── __init__.py
│       └── decorators.py
│
├── .gitignore
├── SETUP.md
└── API_DOCS.md
```

## Quick Start

### Backend Setup
```bash
# Navigate to backend folder
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure MySQL database in config.py

# Run the server
python app.py
```

### Frontend Setup
```bash
# Navigate to frontend folder
cd frontend

# Open index.html in browser or use local server
python -m http.server 8000
# Visit: http://localhost:8000
```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### Expenses
- `GET /api/expenses` - Get all expenses
- `POST /api/expenses` - Create expense
- `PUT /api/expenses/<id>` - Update expense
- `DELETE /api/expenses/<id>` - Delete expense

### Budgets
- `GET /api/budgets` - Get all budgets
- `POST /api/budgets` - Create budget
- `PUT /api/budgets/<id>` - Update budget
- `DELETE /api/budgets/<id>` - Delete budget

## Database Schema

See SETUP.md for detailed database setup instructions.

## Documentation

- [SETUP.md](./SETUP.md) - Detailed setup guide
- [API_DOCS.md](./API_DOCS.md) - API documentation

## Timeline (3-4 Months)

**Month 1:** Backend & Database
**Month 2:** Frontend & Integration
**Month 3:** Features & Polish
**Month 4:** Testing & Deployment

## License

MIT License

---

**Let's build this together! 🚀**
