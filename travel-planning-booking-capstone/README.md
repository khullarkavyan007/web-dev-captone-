# TravelMate — Travel Planning & Booking Platform

Capstone Domain 7 from the supplied handbook. The handbook requires a responsive full-stack application with React, Node/Express, MongoDB, authentication, role-based authorization and an end-to-end travel workflow.

This package contains a complete responsive React UI/demo plus the backend API contract and implementation guide. Because the course materials emphasize that the student must understand the submitted code, the backend implementation is intentionally left for the student to complete if their course rules restrict AI-generated backend work.

## Modules
Authentication/profile; destination discovery; trip planner/itinerary; packages/services; booking request; simulated payment status; booking management; reviews; admin/provider/traveller dashboards.

## Run
```bash
cd client
npm install
npm run dev
```

Client env: `VITE_API_BASE_URL=http://localhost:5000/api`
Server env when you implement it: `MONGO_URI`, `JWT_SECRET`, `PORT`.

Never commit secrets.
