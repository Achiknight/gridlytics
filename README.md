# Gridlytics

An interactive Formula 1 analytics platform that lets users explore historical race data, visualize telemetry, compare drivers and laps, and discover racing insights with AI.

## Overview

Gridlytics is a full-stack web application focused on making Formula 1 data easier to explore and understand. It brings race data, telemetry visualizations, driver and lap comparisons, and AI-assisted analysis together in one place.

## Planned Features

1. **Race Session Explorer:** Browse seasons, Grand Prix weekends, sessions and drivers.
2. **Telemetry Visualizer:** View speed, throttle, braking, RPM and gear data across laps.
3. **Driver & Lap Comparison:** Compare lap and sector times between drivers.
4. **Personal Workspace:** Save comparisons, write and manage analysis notes, and bookmark drivers, sessions and circuits.

## AI Feature

**AI Race Engineer:** Uses the Google Gemini API to explain telemetry differences and answer questions about sessions or laps.

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| ORM and Migrations | SQLAlchemy + Alembic |
| Authentication | JWT + bcrypt |
| External API | OpenF1 API |
| AI | Google Gemini API |
| Deployment | Vercel (Frontend), Render (Backend) |
