# Document Management System (DMS)

> Full-stack business software | PHP & MySQL | Hosted demonstration

[View the software demo](https://twin-lightgray-dogfish-31.hostingersite.com/)

## Overview

A document management system developed as a software demonstration for organizing documents by geographic location, managing access permissions and supporting controlled document deletion.

## Project scope

The demo was designed around the following requirements:

| Module | Purpose |
| --- | --- |
| Authentication | User login and access to the application |
| Administration | Central dashboard for document and user management |
| Role-based access | Different levels of authority for administrators and other users |
| Document organization | City and locality-based document classification |
| Search | Locate documents using city and locality information |
| Archive | Move deleted documents to an archive |
| Permanent deletion | Restrict permanent document removal to administrators |

## Conceptual architecture

```mermaid
flowchart TD
    U[User] --> A[Authentication]
    A --> B[Role-based authorization]
    B --> D[Document dashboard]
    D --> S[Search and categorization]
    D --> R[Archive workflow]
    D --> M[(MySQL database)]
    R --> P[Admin-only permanent deletion]
```

## Technology stack

- PHP — application/backend development
- MySQL — relational data storage
- Hostinger — hosted demo

## Development status

This is a portfolio case study for a demo application. The features above describe the intended project scope; the live deployment, implementation details and security controls have not been independently tested.

## Source and privacy

This repository does not currently contain application source code, database exports or credentials. Do not publish client documents, employee records, secrets or proprietary code without authorization.
