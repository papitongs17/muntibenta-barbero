# MuntiBentaBarbero

A Multi-Vendor E-Commerce and Service Booking Platform for Barbershops and Salons in Muntinlupa City.

## Overview

MuntiBentaBarbero is a comprehensive platform that enables:
- Multiple barbershops and salons to list and manage their services
- Customers to browse, book, and rate services
- Admins to manage platform operations and vendors
- Session-based authentication with role-based access control

## Monorepo Structure

```
muntibenta-barbero/
├── apps/
│   ├── backend/          # Nest.js API server
│   └── frontend/         # React web application
├── docker-compose.yml    # Docker services orchestration
├── package.json          # Root workspace configuration
└── README.md             # This file
```

## Tech Stack

### Backend
- **Framework**: Nest.js (Node.js)
- **Database**: PostgreSQL
- **Authentication**: Session-based (Express Session)
- **ORM**: TypeORM

### Frontend
- **Framework**: React
- **State Management**: Redux
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios

## Getting Started

### Prerequisites
- Node.js (v18+)
- Yarn
- Docker & Docker Compose

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/papitongs17/muntibenta-barbero.git
   cd muntibenta-barbero
   ```

2. Install dependencies:
   ```bash
   yarn install
   ```

3. Set up environment variables:
   ```bash
   cp apps/backend/.env.example apps/backend/.env
   cp apps/frontend/.env.example apps/frontend/.env
   ```

4. Start services with Docker Compose:
   ```bash
   docker-compose up -d
   ```

## Development

Run all services in development mode:
```bash
yarn dev
```

Or run individually:
```bash
# Backend
cd apps/backend && yarn dev

# Frontend
cd apps/frontend && yarn dev
```

## Features (Planned)

- ✅ Monorepo structure
- ✅ User authentication & authorization
- ⏳ Vendor management
- ⏳ Booking system
- ⏳ Payment processing
- ⏳ Ratings & reviews

## License

MIT License
