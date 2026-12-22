# US-002: Set Up Flyway Database Migrations

**Epic:** Epic 0 – Application Setup & Foundation  
**Type:** Technical Story  
**Module:** `common`

## User Story
As a developer, I want Flyway configured for versioned SQL migrations so that every schema change across `identity`, `catalog`, and `booking` is tracked and reproducible.

## Scope
* Add `flyway-core` and `flyway-mysql` (compatible with MariaDB) dependencies.
* Create `src/main/resources/db/migration/` directory.
* Add initial migration `V1__init_baseline.sql` (or first schema script).

## Acceptance Criteria
- [ ] Flyway executes automatically on Spring Boot startup.
- [ ] `flyway_schema_history` table is created in MariaDB.
- [ ] Re-running the app against an already-migrated DB succeeds with no changes.