# Guard Shack

**Operations software for community and municipal swimming pools** — gate admissions, season passes, concessions point-of-sale and inventory, and a lifeguard time clock, in one web app.

Guard Shack runs in production at a municipal pool in Iowa, where it replaced paper sign-in logs, hand-counted concession sheets, and paper timecards with a single audit trail the city office can report on at month end.

> Built and maintained by [Jonathan Greazel](https://github.com/jgreazel).

---

## What it does

| Area | Capabilities |
| --- | --- |
| **Admissions** | Daily gate check-ins, season-pass lookups, voids, admission reports |
| **Season passes** | Pass types per season, patrons and households, pass history |
| **Concessions POS** | Register screen, categories, stock levels, restocking, voided sales |
| **Inventory audit** | Item change log of who changed what price or quantity, and when |
| **Time clock** | Lifeguard clock-in/out, hour codes, admin timecard corrections, hours report |
| **Schedules & files** | Shift schedules; certification/document storage (S3) |
| **Reports** | Printable admission, purchase, hours and change-log reports; saved reports |
| **Multi-tenant** | Organizations and memberships, so one deployment can serve several pools |

## Tech stack

- **Next.js** (pages router) + **TypeScript**, styled with **Tailwind CSS** and **Ant Design**
- **tRPC** + **React Query** for end-to-end typed APIs
- **Prisma** ORM on **MySQL** (any MySQL-compatible host: PlanetScale, Railway, Aiven, self-hosted)
- **Clerk** for authentication
- **AWS S3** for document uploads (pre-signed URLs)
- **Upstash Redis** for API rate limiting

---

## Self-hosting

### Prerequisites

- Node.js 24 and npm
- A MySQL 8 database
- A [Clerk](https://clerk.com) application (free tier works)
- An S3 bucket plus an IAM user limited to that bucket (only needed for document storage)
- An [Upstash](https://upstash.com) Redis database (free tier works)

### 1. Clone and install

```bash
git clone https://github.com/jgreazel/proto-2.git guard-shack
cd guard-shack
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
cp .env.example .env.development   # used by the db:* scripts
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | yes | MySQL connection string, e.g. `mysql://user:pass@host:3306/guardshack` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | yes | Clerk publishable key |
| `CLERK_SECRET_KEY` | yes | Clerk secret key |
| `UPSTASH_REDIS_REST_URL` | yes | Upstash Redis REST URL (rate limiting) |
| `UPSTASH_REDIS_REST_TOKEN` | yes | Upstash Redis REST token |
| `AWS_REGION` | for files | S3 bucket region |
| `AWS_BUCKET` | for files | S3 bucket name |
| `AWS_ACCESS_KEY_ID` | for files | IAM access key scoped to the bucket |
| `AWS_SECRET_ACCESS_KEY` | for files | IAM secret key |

`.env*` files are gitignored. Never commit real values.

### 3. Create the database schema

For a **new, empty database**, push the Prisma schema directly:

```bash
npx prisma db push        # reads DATABASE_URL from .env
```

The files in `prisma/migrations` upgrade databases that predate multi-tenancy. They assume the original tables already exist, so don't run `migrate deploy` against an empty database.

### 4. Run it

```bash
npm run dev               # http://localhost:3000
```

Sign up through Clerk, then create your organization (your pool) on first login.

---

## Deploying

### Vercel (recommended)

1. Import the repo in Vercel.
2. Add every variable from the table above under **Project → Settings → Environment Variables**.
3. From your machine, create the schema in the production database once: `DATABASE_URL="<production url>" npx prisma db push`.
4. Add your production domain to the Clerk application's allowed origins.

### Docker / any Node host

Guard Shack is a standard Next.js app, so any Node 24 host works:

```dockerfile
FROM node:24-alpine
RUN apk add --no-cache openssl   # required by the Prisma engine
WORKDIR /app
COPY package*.json ./
COPY prisma ./prisma
RUN npm ci
COPY . .
RUN SKIP_ENV_VALIDATION=1 npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

The repo's `.dockerignore` keeps `.env*` files out of the build context, so secrets never end up in an image layer. Pass them at runtime instead (`docker run --env-file .env -p 3000:3000 guard-shack`), and run `npx prisma db push` against an empty database before the first start.

---

## Contributing

Issues and pull requests are welcome. If you run a pool and want to try Guard Shack, open an issue and I'm happy to help you get set up.

## License

[MIT](LICENSE) © 2023–2026 Jonathan Greazel
