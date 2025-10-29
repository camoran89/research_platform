# Clinical Research Platform

## Overview
A platform for managing clinical research data, supporting forms, Excel, photos, and videos. Data is stored in external BlobStorage, processed for valuable results, and managed with MongoDB (Kubernetes), Redis (sessions), and real-time features. Includes user roles, permissions, activity logging, and admin management.

## Tech Stack
- Backend: NestJS
- Frontend: Angular
- Database: MongoDB (Kubernetes)
- Session Store: Redis
- Storage: BlobStorage
- Real-time: WebSockets
- Deployment: Minikube

## Features
- User roles and permissions
- Admin user management
- Multimedia file handling
- Activity logging
- Security: password encryption, auto logout
- Database backups
- Global config files

## Quality Attributes
- Performance
- Availability
- Security

## Setup
1. Backend: NestJS
2. Frontend: Angular
3. MongoDB & Redis: Kubernetes manifests
4. BlobStorage: External integration
5. Real-time: WebSockets
6. Global config: `/config` directory

## Documentation
See `/docs` for more details.