# Kimi Agent Builder Platform

A comprehensive, production-ready, no-code AI agent builder platform powered by the Kimi K2.5 engine.

## Prerequisites

- Node.js 20+
- PostgreSQL
- Optional: Docker and Docker Compose

## Getting Started

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Environment Variables**
   Copy the example environment file and update it with your real credentials:
   ```bash
   cp .env.example .env
   ```

3. **Database Setup**
   Run Prisma migrations or generate the client:
   ```bash
   npx prisma generate --schema=packages/db/prisma/schema.prisma
   ```

4. **Run Development Server**
   ```bash
   npm run dev
   ```

## Docker Setup

To run the application and the database using Docker:

```bash
docker-compose up -d
```
