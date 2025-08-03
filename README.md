# User Service

A microservice for user management, authentication, and authorization.

## Quick Start

```bash
npm install
npm run dev
```

## Documentation

See the `/docs` folder for detailed documentation:
- [Service Overview](./docs/README.md)
- [Architecture](./docs/architecture.md)
- [API Documentation](./docs/api.md)

## Dependencies

This service integrates with:
- Payment Service (for subscription validation)
- Notification Service (for user communications)
- Analytics Service (for user behavior tracking)

## Environment Variables

Copy `.env.example` to `.env` and configure:
- `MONGODB_URI`
- `REDIS_URI`
- `JWT_SECRET`
- `PAYMENT_SERVICE_URL`