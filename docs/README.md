# User Service

## Overview
The User Service is a core microservice responsible for user management, authentication, and authorization within our platform. It serves as the central hub for all user-related operations and integrates with multiple downstream services.

## Purpose
- User registration and profile management
- Authentication and JWT token generation
- Role-based access control (RBAC)
- User session management
- Password reset and email verification

## Service Dependencies

### Downstream Services
The User Service communicates with the following services:

#### Payment Service
- **Purpose**: Validates user payment status for premium features
- **Integration**: REST API calls to `/api/v1/users/{userId}/payment-status`
- **Dependency Level**: High - Required for feature access control
- **Fallback**: Graceful degradation to free tier features

#### Notification Service
- **Purpose**: Sends welcome emails, password reset notifications
- **Integration**: Message queue (RabbitMQ) for async notifications
- **Dependency Level**: Medium - Non-blocking operations
- **Fallback**: Log notification failures for retry

#### Analytics Service
- **Purpose**: Tracks user behavior and login events
- **Integration**: Event streaming via Kafka
- **Dependency Level**: Low - Fire-and-forget events
- **Fallback**: Local logging if service unavailable

### External Dependencies
- **MongoDB**: Primary user data storage
- **Redis**: Session caching and rate limiting
- **Auth0**: Optional SSO integration
- **SendGrid**: Email delivery service

## API Endpoints

### Authentication
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/logout` - User logout
- `POST /api/v1/auth/refresh` - Token refresh

### User Management
- `GET /api/v1/users/{id}` - Get user profile
- `PUT /api/v1/users/{id}` - Update user profile
- `DELETE /api/v1/users/{id}` - Delete user account

## Cross-Service Communication
The User Service acts as an authentication gateway for other services. Services that depend on User Service include:
- **Payment Service**: Validates user identity for payment operations
- **Order Service**: Retrieves user information for order processing
- **Support Service**: Accesses user data for customer support
- **Admin Dashboard**: User management and analytics