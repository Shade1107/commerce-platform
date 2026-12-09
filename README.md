# Commerce and Inventory Management System

An internal Commerce and Inventory Management System for a single business. The initial MVP is intended for the business owner and authorized staff; it does not include a customer-facing storefront.

The repository currently contains an existing React frontend prototype and an ASP.NET Core Web API baseline. The frontend still includes prototype storefront routes and admin screens from the earlier direction, but these are mock-data implementations and have not been changed as part of this roadmap preparation.

## Objectives

- Finalize the business requirements and operational workflows.
- Design a reliable database model for commerce, inventory, orders, and related business rules.
- Build ASP.NET Core Web APIs and the internal admin dashboard progressively by module.
- Keep the backend reusable for a future customer-facing storefront.

## Current development status

This repository is being prepared for the revised roadmap.

Implemented or currently present:

- React, TypeScript, and Vite frontend structure with mock-data prototype screens.
- Existing frontend prototype routes for admin and storefront experiences, preserved for future refinement.
- ASP.NET Core Web API project targeting .NET 10.
- Existing health-check API endpoint and baseline OpenAPI setup.
- Local project configuration and dependency manifests.

Not yet implemented:

- Finalized business requirements and database design.
- PostgreSQL integration, Entity Framework Core entities, or migrations.
- Commerce and inventory API modules.
- Authentication and authorization.
- A connected internal admin dashboard.
- A customer-facing storefront as part of the MVP.

## Technology stack

| Layer | Technology | Current status |
|---|---|---|
| Backend | ASP.NET Core Web API (.NET 10) | Baseline project and health endpoint present |
| Frontend | React + TypeScript + Vite | Existing prototype preserved |
| Database | PostgreSQL | Planned |
| ORM | Entity Framework Core | Planned |
| Frontend routing and styling | React Router and Tailwind CSS | Present in the existing frontend |

## Development roadmap

### Phase 1: Database Design

- Finalize business requirements.
- Design database tables, relationships, constraints, and business rules.
- Document the ER diagram and important calculations.

### Phase 2: Backend APIs and Admin Dashboard

- Develop ASP.NET Core Web APIs.
- Develop the React internal admin dashboard alongside the corresponding backend modules.
- Integrate and test each module progressively.

This is the current MVP direction. The existing frontend is the starting point for the future admin dashboard, but it is not yet connected to the backend.

### Phase 3: Customer-facing Storefront

- Develop the public storefront as a future extension.
- Reuse the existing backend where appropriate.

This phase is not part of the current MVP. No separate storefront project is planned at this stage.

## Project structure

```text
commerce-platform/
├── backend/
│   └── Commerce.Api/
│       ├── Controllers/       Existing API controllers
│       ├── Properties/        Local launch settings
│       ├── Program.cs         API application startup
│       └── *.csproj           .NET 10 project configuration
├── frontend/
│   ├── public/                Static frontend assets
│   └── src/
│       ├── components/        Reusable UI components
│       ├── context/           Client-side state
│       ├── data/              Existing mock data
│       ├── layouts/           Existing admin and storefront layouts
│       ├── lib/               Frontend helpers
│       ├── pages/              Existing prototype pages
│       └── types/             TypeScript types
├── docs/
│   ├── requirements/          Business requirements documentation
│   ├── database/              Database design documentation
│   └── architecture/          Architecture and technical decisions
├── .gitignore
└── README.md
```

The `backend/` and `frontend/` implementations remain in their existing locations. The documentation directories are prepared for the work in the roadmap and are intentionally empty until their contents are defined.

## Running the existing projects

### Frontend

Node.js 20 or later is required.

```bash
cd frontend
npm install
npm run dev
```

The frontend currently runs independently with mock data. Its existing prototype routes include `/` for the storefront prototype and `/admin` for the admin prototype; neither is connected to the API yet.

To create a production build:

```bash
npm run build
```

### Backend

The API project can be run with the .NET 10 SDK:

```bash
cd backend/Commerce.Api
dotnet run
```

The existing health endpoint is available at `/api/health` when the API is running.

## Scope notes

This is a single-business internal system, not a completed e-commerce platform. Database integration, authentication, business modules, and the public storefront will be addressed only as they are reached in the roadmap.
