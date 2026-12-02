# KidsKart

> Full-stack children's retail storefront with product and authentication APIs.

## Overview
A MERN-style e-commerce project combining a React client with an Express and MongoDB backend.

## Key components
| Component | Technology |
| --- | --- |
| Storefront | React, Vite, Bootstrap |
| State and requests | Redux Toolkit, Axios |
| API | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication dependencies | bcryptjs, JSON Web Token |

## Quick start
Clone the repository, then use two terminals.

```bash
git clone https://github.com/vitesh9876/KidsKart.git
cd KidsKart/server
npm ci
```

Configure a local `.env` with your own `MONGO_URI`, optional `PORT` (defaults to 5000), and any authentication settings required by the auth controller. Never commit credentials.

```bash
npm run dev
```

In a second terminal, from the repository root:

```bash
cd server/client
npm install
npm run dev
```

## API overview
- `/api/auth` — authentication routes.
- `/api/products` — product routes.
- `/` — API health response.

## Project layout
- `server/client/` — web application.
- `server/controllers/`, `server/routes/`, `server/models/` — backend implementation.
- `server/seed.js` — seed script; use only with a disposable development database.

## Development notes
Review environment configuration, CORS, authentication and database permissions before deployment. Do not use real customer data in a demo.

## License
[All rights reserved](LICENSE) for original project materials.
