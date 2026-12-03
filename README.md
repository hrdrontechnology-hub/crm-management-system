# CRM Management System

A full-stack CRM (Customer Relationship Management) app to track leads through your sales pipeline.

## Features
- Kanban-style board with stages: Lead → Contacted → Proposal Sent → Closed Won
- Add new leads with name, email, company, and deal value
- Drag leads across stages with a dropdown
- All data saved to PostgreSQL

## Tech Stack
- **Frontend:** React + Vite
- **Backend:** Node.js + Express
- **Database:** PostgreSQL

## Getting Started

### Prerequisites
- Node.js
- PostgreSQL

### Setup

1. **Create the database**
```bash
psql -U postgres -c "CREATE DATABASE portfolio;"
psql -U postgres -d portfolio -f database.sql
```

2. **Configure the backend**
```bash
cd backend
cp .env.example .env
# Edit .env and set your PostgreSQL password
```

3. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
```

4. **Start the app**

In one terminal:
```bash
cd backend && node server.js
```

In another terminal:
```bash
cd frontend && npm run dev
```

5. Open [http://localhost:5173](http://localhost:5173)

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/leads | Get all leads |
| POST | /api/leads | Add a new lead |
| PATCH | /api/leads/:id | Update lead stage |
| DELETE | /api/leads/:id | Delete a lead |
