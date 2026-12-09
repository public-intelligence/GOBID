# Data Extraction and Import Mechanisms

This document describes how institutions and authorized administrators can extract and import non-personal and operational data from **GOB-ID** using open, non-proprietary formats. It supports DPGA Indicator 6 (Mechanism for Extracting Data).

## 1. Supported Open Formats

- **JSON** over a versioned REST API (`/api/v1/...`), described with the OpenAPI specification.
- **SQL** scripts for the complete GOB-ID database structure (`GobID-DB/`), which document every table and stored procedure.

## 2. Available Today

Authorized administrators can read the configuration of GOB-ID through the REST API. Every endpoint below requires a token with the corresponding permissions.

- **API documentation:**
  - The GOB-ID API serves its OpenAPI description and Swagger UI at `/swagger`.
  - IdentityHub serves its OpenAPI description and a Scalar reference when it runs in the Development environment.
- **Organizations and their applications:**
  - `GET /api/v1/Organization/{orgId}` and `GET /api/v1/Organization/contacts/{orgId}`;
  - `GET /api/v1/OrganizationApplication/Organization/{organizationId}`: the applications installed in an organization.
- **Applications, roles and permissions:**
  - `GET /api/v1/Application/{appId}`;
  - `GET /api/v1/Role/{roleId}` and `GET /api/v1/RoleClaim/{id}`;
  - `GET /api/v1/applications/{applicationId}/credentials`: the machine-to-machine credentials of an application, without their secrets.
- **Access policies:**
  - `GET /api/v1/Policy/organization/{organizationId}` and `GET /api/v1/Policy/{policyId}`;
  - `GET /api/v1/PolicyType`.
- **Users and staff:**
  - `GET /api/v1/User/{userId}` and the related user endpoints;
  - `GET /api/v1/Personnel/organization/{organizationId}`.
- **Usage metrics:** `GET /api/v1/DashBoard/metrics` and `GET /api/v1/DashBoard/registrations`.
- **IdentityHub (internal network only):**
  - `GET /api/person` and `GET /api/organization` list persons and legal entities;
  - `POST /api/person/bulk` imports several persons at once in JSON.

Database administrators of a deploying institution can also export the GOB-ID and IdentityHub databases with the standard tools of their database engine (`pg_dump` for PostgreSQL, or SQL Server tools), because the full schema is published in `GobID-DB/` and in the IdentityHub EF Core migrations. The [deployment runbook](deployment.md#backups) describes backups, and the [database chapter](database.md) documents every table and stored procedure.

## 3. Known Gaps

- **No one-click export:** There is no single endpoint that exports the complete configuration of an organization (applications, roles, permissions and policies) as one portable file. Today it is assembled from the endpoints above.
- **Personal data:** User, person and staff endpoints return personal data. Any export that includes them must be handled according to the [Privacy Policy](../PRIVACY.md) and applicable law.
