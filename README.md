# Taskflow | Module 19.5

Updating and Deleting Users with Drizzle, Debugging Express and Validating Requests with Zod

## Run locally

Use Bun, Node.js and an empty local PostgreSQL database. Run these commands from the folder containing package.json. If you already have a .env file, keep it.

```powershell
bun install --frozen-lockfile
Copy-Item .env.example .env
```

Set DATABASE_URL in .env to your own local database. Keep PORT=9000 unless that port is busy. Never commit credentials.

```powershell
bun run db:migrate
bun run dev
```

Open http://localhost:9000/ and check for a successful response. Import both files from postman and select Taskflow — Local. Match baseUrl to PORT. Use a disposable database for the collection because it creates, updates and deletes test users.

## Follow one request

1. POST /api/users with {"name":" Mira ","age":22,"email":"MIRA@example.com"}. Expect 201, Mira and mira@example.com. Save the returned id.
2. GET /api/users and GET /api/users/:id. Replace :id with the saved number.
3. PATCH /api/users/:id with {"age":23}. Expect 200. Retry with {} for 400. An email owned by another user gives 409.
4. DELETE /api/users/:id once for 200. Repeat for 404.

Follow src/modules/user/user.routes.ts into src/middlewares/validateRequest.ts. Then read the controller, service and repository. POST and PATCH validate the body. Use numeric path IDs.

## Practice

Read https://zod.dev/basics and https://zod.dev/api. Try a blank name, a fractional age and an invalid email in one request. Compare error.fieldErrors with error.formErrors for an empty PATCH. Set a breakpoint in getUserById and follow the early return for a missing user.
Run the standalone playground with `bun x tsx src/playground/zod.ts`. It does not connect to PostgreSQL.
