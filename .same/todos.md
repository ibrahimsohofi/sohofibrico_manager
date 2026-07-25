# Task: Create README documentation

## Goal
Write accurate, professional README files for the monorepo and each package.

## Plan
- [ ] Root `README.md` - monorepo overview, architecture, ports, quick start
- [ ] `products_manager/README.md` - inventory app (React + TS + Vite, port 5173/5000)
- [ ] `products_manager/backend/README.md` - Express API reference (port 5000)
- [ ] `sales_manager/README.md` - sales app (React JSX + Vite, port 3001 API)
- [ ] `sales_manager/server/README.md` - Express API reference (port 3001)
- [ ] `databases/README.md` - SQL dumps, schemas, import order

## Verified facts (from source)
- Root `package.json` dev = concurrently both apps
- products_manager: backend `backend/server.js`, PORT 5000, DB `products_manager`, Vite proxy `/api` -> :5000
- sales_manager: `server/server.js` PORT 3001, DB `bricojamal`; root `sales_manager/server.js` is a products API mirror that defaults to PORT 5000 (conflict risk)
- i18n: fr (fallback) + ar with RTL; currency MAD
- Committed `.env` files exist in repo (security note)
