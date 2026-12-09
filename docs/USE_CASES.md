# GOB-ID: Use Cases

This document describes who uses GOB-ID and what they can do with it. It is the functional overview of the platform. Step-by-step instructions, with screenshots, are in the user manual ([English](User_Manual_GOB-ID.pdf) · [Español](Manual_Usuario_GOB-ID.pdf)). How a client application connects is in the [integration guide](integration.md).

## Actors

| Actor | Description |
|---|---|
| Administrator | Staff member who registers the institution, its applications, users, roles and access policies, and monitors sessions from the administration console. |
| User | Person who signs in to government applications with a GOB-ID account. |
| Member of the public | Person who creates their own account in an application marked as public. |
| Client application | Government system that sends people to GOB-ID to sign in and receives a token with their permissions. |
| Service | System without a person that obtains a token with a machine-to-machine credential. |

## Use cases

Each use case starts with its job to be done: **When** [situation], **I want to** [action], **so that** [outcome].

### UC-01 Register the institution

**When** a new institution is going to use GOB-ID, **I want to** register it with its legal entity and contacts, **so that** I can link applications and users to it.

- Find the legal entity by tax ID, or register it if it does not exist.
- Register the organization with its name, acronym, address, contact details and up to five contacts.
- View, edit, deactivate or delete organizations.

### UC-02 Register and connect an application

**When** a new system is going to use GOB-ID, **I want to** register it with its permissions and link it to my organization, **so that** its users can sign in with GOB-ID.

- Create the application with its name, code, redirect URL and permissions, and mark it as public if anyone may create their own account.
- Link it to an organization with its access type (JWT or Active Directory), or unlink it.
- Create machine-to-machine credentials with an expiry and specific permissions.

### UC-03 Define roles and permissions

**When** an application already has permissions, **I want to** group them into roles, **so that** I can assign them to users together.

- Create roles from the application's permissions.
- Edit a role's permissions or delete it, after checking how many users have it.

### UC-04 Manage people, users and staff

**When** a person needs to work in the institution's applications, **I want to** register them and give them access, **so that** they have only the permissions they need.

- Find a person in the shared registry, or register them with their identity document.
- Create a user from that person, edit it, require a password change, deactivate or delete it.
- Link the user to applications with a role in each one.
- Record the staff member's payroll position, functional position and location.

### UC-05 Control access with policies

**When** access must be limited to certain IP addresses or times, **I want to** create access policies, **so that** people can only sign in under the allowed conditions.

- Create a policy by IP range or by time window that allows or denies access.
- Assign policies to a user for each application.

### UC-06 Monitor and revoke sessions

**When** I need to know who has signed in, **I want to** review the active sessions, **so that** I can spot and stop access I do not recognize.

- See each session's person, IP address, application, last activity and expiry.
- Revoke the sessions of one application, or all sessions during a security incident.
- See monthly sign-in and access figures on the dashboard.

### UC-07 Sign in to an application (user)

**When** I am going to use a government application, **I want to** sign in with my GOB-ID account, **so that** I do not need a different password for each system.

- Open the application's sign-in page, which shows the application's name.
- Sign in with email and password, and optionally remember a trusted device.
- Recover a forgotten password by email.

### UC-08 Create an account in a public application (member of the public)

**When** I do not have an account in a public application, **I want to** create one with my identity document, **so that** I can start using it without waiting for an administrator.

### UC-09 Integrate an application or service

**When** a team builds a system that must identify its users, **I want to** connect it to GOB-ID, **so that** it does not need its own sign-in.

- Send people to GOB-ID's sign-in page and exchange the returned code for an access token and a refresh token.
- Validate tokens with the application's own key and read the permissions in the token.
- For services without a person, obtain a token with a machine-to-machine credential.

## Cross-cutting requirements

- **One sign-on.** Every connected application uses the same sign-in and account.
- **Separation of concerns.** Identity (who you are), institutional relationship (where you work) and permissions (what you can do) are kept apart.
- **Access control.** Permissions by role, and policies by IP range or time window, are checked at sign-in, on every token refresh and on every request.
- **Safe credentials.** Passwords and client secrets are stored as BCrypt hashes, codes and refresh tokens as SHA-256 hashes, tokens are short-lived, and failed sign-ins are throttled.
- **Traceability.** Sign-ins, security events, access-policy decisions and administrative changes are logged.
