# Project Instructions

## Project Overview

This repository contains an internal Commerce and Inventory Management System for a single retail business.

The system is being developed with:

- Backend: ASP.NET Core Web API (.NET 10)
- Frontend: React, TypeScript and Vite
- Database: PostgreSQL
- ORM: Entity Framework Core

The initial product is an internal administration system. A customer-facing storefront is outside the current MVP scope.

## Before Making Changes

1. Read this file before working on the project.
2. Read relevant documentation under `docs/` before changing business logic, database structures or architecture.
3. Inspect the existing codebase before proposing or making structural changes.
4. Do not assume that a proposed feature or design decision has already been approved.
5. If documentation conflicts with the existing implementation, explain the conflict and ask for clarification when it affects business behavior.

## Business Requirements

- Treat `docs/requirements/business-requirements.md` as the source of truth for confirmed business requirements.
- Do not invent business workflows or requirements.
- Do not introduce features outside the agreed MVP scope without discussing them first.
- Preserve the distinction between confirmed decisions, proposals and unresolved questions.
- Do not silently change an agreed business rule for technical convenience.

## Database Design

- Treat `docs/database/database-design.md` as the source of truth for the approved logical database design.
- Treat `docs/database/data-dictionary.md` as the source of truth for approved column definitions and data types.
- Before changing tables, relationships, constraints or financial calculations, explain the reason and impact.
- Do not generate or modify EF Core migrations until the database design has been reviewed and explicitly approved.
- Do not add tables merely to make the design more abstract or generic.
- Prefer the simplest design that correctly supports the documented business requirements.
- Preserve historical financial and inventory values where required by the business rules.

## Technical Standards

### Backend

- Use ASP.NET Core Web API with the existing .NET 10 project structure.
- Use Entity Framework Core for database access.
- Use Fluent API for entity configurations and database constraints.
- Keep business logic out of controllers.
- Use clear separation between API endpoints, application/business logic and persistence concerns.
- Follow the existing project conventions unless there is a good reason to change them.

### Database

- Use PostgreSQL.
- Use `DECIMAL` for financial, quantity, weight and exchange-rate values where appropriate.
- Never use `float`, `double` or PostgreSQL floating-point types for financial calculations.
- Use `DATE` for date-only values.
- Use `TIMESTAMPTZ` for event timestamps.
- Store timestamps consistently in UTC and use `Asia/Yangon` for business-facing date and time interpretation.
- Use explicit foreign keys, unique constraints, check constraints and indexes where they protect business invariants.
- Do not rely exclusively on frontend validation for data integrity.

### Inventory and Financial Integrity

- Inventory movements and current stock balances must be updated atomically.
- Prevent normal sales from producing negative inventory.
- Preserve historical unit-cost snapshots for sales and inventory transactions.
- Apply the documented perpetual Weighted Average Cost method consistently.
- Ensure purchase-cost and shipment-cost allocations reconcile to their source totals.
- Handle rounding residuals deterministically.
- Use database transactions and concurrency-safe updates where required.

### Frontend

- Use React with TypeScript and Vite.
- Use React Router for client-side routing.
- Use TanStack Query for server-state management and API data fetching.
- Use Tailwind CSS for styling, following existing project conventions.
- Preserve the existing React and TypeScript frontend prototype.
- Do not remove or rewrite existing screens without discussing the reason.
- The current MVP priority is the internal administration interface.
- Keep the interface simple, consistent and maintainable.

## Development Workflow

For substantial changes:

1. Inspect the relevant implementation and documentation.
2. Explain the proposed approach.
3. Identify assumptions, risks and affected areas.
4. Wait for approval when a change alters confirmed requirements or architecture.
5. Implement in small, understandable steps.
6. Verify the result with appropriate tests or checks.
7. Summarize changed files, behavior and any remaining issues.

Do not implement the entire application in one large change.

## Database Migration Workflow

Before creating migrations:

1. Review the complete logical database design.
2. Identify unresolved relationships, constraints and data-integrity rules.
3. Present any proposed schema changes with explanations.
4. Obtain approval for the final schema.
5. Implement entity classes and Fluent API configurations.
6. Generate migrations.
7. Review the generated migration before applying it.
8. Verify the resulting database schema.

Never apply destructive schema changes without explicit approval.

## Communication

- Explain technical decisions in clear, straightforward language.
- Challenge questionable assumptions constructively.
- Do not agree with a design merely because it was suggested.
- Explain trade-offs when multiple approaches are reasonable.
- Prefer minimal, focused changes over unnecessary refactoring.
- Do not conceal unresolved issues or claim that untested functionality works.

## Scope Control

Do not introduce the following into the MVP without approval:

- Customer accounts or customer authentication.
- A public customer-facing storefront.
- A full accounting system.
- Complex courier remittance reconciliation.
- Multi-package delivery support.
- Features that are only hypothetical and have no current business requirement.
