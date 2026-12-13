# Bank App - React Account Management

A modern React practice project for managing customer bank accounts with a clean UI. Built with React 19, Vite, React Router, Context API, and Axios connecting to a JSON Server REST API.

## Features

- **View Accounts** - List all customer accounts with account type badges
- **Add Accounts** - Form validation for customer name, 6-digit account number, and account type
- **Delete Accounts** - Remove accounts with confirmation feedback
- **Real-time Counter** - Header shows total account count that updates dynamically
- **Responsive Design** - Works on desktop and mobile devices
- **Loading & Error States** - Proper UX for API interactions

## Tech Stack

- **Frontend**: React 19, React Router v7, Vite 6
- **State Management**: React Context API
- **API Client**: Axios
- **Mock Backend**: JSON Server
- **Styling**: Vanilla CSS with CSS Variables

## Run Locally

Requires Node.js 20 or newer.

```sh
# Install dependencies
npm ci

# Start the API server (runs on http://127.0.0.1:3001)
npm run server

# In a separate terminal, start the dev server
npm run dev
```

Open the URL Vite prints (typically `http://localhost:5173`). The API runs at `http://127.0.0.1:3001` and persists changes to `db.json`.

Set `VITE_API_URL` before starting Vite to use a different API address:
```sh
VITE_API_URL=http://localhost:3001 npm run dev
```

## Project Structure

```
src/
├── api.js              # Axios instance configuration
├── App.jsx             # Main app with routing
├── main.jsx            # Entry point
├── style.css           # Global styles
├── context/
│   └── BankContext.jsx # Global state & API methods
├── components/
│   ├── AccountCard.jsx # Individual account display
│   ├── AccountForm.jsx # Add account form
│   ├── AccountsStatus.jsx # Loading/error wrapper
│   ├── Header.jsx      # Navigation & account counter
│   ├── Footer.jsx      # Simple footer
│   ├── Home.jsx        # Home page layout
│   └── Main.jsx        # Account grid display
└── pages/
    ├── AddAccount.jsx  # Add account page
    └── About.jsx       # About page
```

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/accounts` | Load all accounts |
| POST | `/accounts` | Create new account |
| DELETE | `/accounts/:id` | Delete account |

## Build for Production

```sh
npm run build
```

Outputs optimized production build to `dist/`.

## Learning Objectives

This project demonstrates:
- React Context for global state management
- React Router for SPA navigation
- Axios for API communication
- Form validation & controlled inputs
- Component composition patterns
- Error boundaries & loading states