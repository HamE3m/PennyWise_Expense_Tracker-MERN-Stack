# PennyWise

A budget planner and expense tracker built with the MERN stack. Users can sign up, set a monthly budget, record transactions, and see their spending in charts.

## Screenshots

### Dashboard
![Dashboard](Screenshots/Dashboard.png)

### Budget
![Budget](Screenshots/Budget.png)

## Features

- Sign up and log in, with passwords hashed using bcrypt
- Set and manage a monthly budget
- Add and view transactions
- Monthly spending chart
- Monthly transaction history
- Profile page

## Tech Stack

**Frontend:** React 18, Vite, Chakra UI, Chart.js (react-chartjs-2), React Router

**Backend:** Node.js, Express, Mongoose, bcryptjs

**Database:** MongoDB (Atlas or any other MongoDB deployment)

## Project Structure

```
PennyWise/
├── backend/
│   ├── config/          # Database connection
│   ├── controllers/     # Request handlers
│   ├── models/          # Mongoose schemas
│   ├── routes/          # API routes
│   └── server.js
├── frontend/
│   └── src/
│       ├── components/  # Reusable UI components and charts
│       ├── context/     # Auth context
│       ├── pages/       # Page-level views
│       ├── App.jsx
│       └── main.jsx
└── package.json         # npm workspaces root
```

## Getting Started

### Prerequisites

- Node.js 18 or later and npm 8 or later
- A MongoDB database (a local install or a free MongoDB Atlas cluster)

### Installation

```bash
git clone https://github.com/HamE3m/PennyWise_Expense_Tracker-MERN-Stack.git
cd PennyWise_Expense_Tracker-MERN-Stack
npm install
```

Run `npm install` once from the project root. The project uses npm workspaces, so it installs dependencies for both `backend` and `frontend`.

### Environment Variables

Create a file named `.env` inside `backend/` and add:

```env
MONGO_URI=your_mongodb_connection_string
```

The backend listens on port 5000.

### Run the App

```bash
npm start
```

This starts the backend and the frontend together. The frontend runs at `http://localhost:5173` by default.

To run them separately:

```bash
npm run server   # backend
npm run client   # frontend
```

### Build for Production

```bash
npm run build
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs backend and frontend together |
| `npm run server` | Runs the backend with nodemon |
| `npm run client` | Runs the Vite dev server |
| `npm run build` | Builds the frontend |

## License

MIT
