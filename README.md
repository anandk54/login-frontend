# Login/Register Frontend

A modern React login and registration page ready for backend integration.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open http://localhost:3000 in your browser

## Backend Integration

The form is ready for backend integration. In `src/components/AuthForm.jsx`, find the `handleSubmit` function and uncomment the fetch call:

```javascript
const response = await fetch(`http://localhost:8000${endpoint}`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(payload)
})
const data = await response.json()
```

### API Endpoints Expected

- **Login**: `POST /api/auth/login`
  - Body: `{ email, password }`

- **Register**: `POST /api/auth/register`
  - Body: `{ name, email, password, confirmPassword }`

## Features

- ✅ Modern, responsive design
- ✅ Toggle between Login and Register
- ✅ Form validation
- ✅ Loading states
- ✅ Beautiful animations
- ✅ Dark theme with glassmorphism
