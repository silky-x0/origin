# Origin Application

A modern web application built on **Next.js 16**, **React 19**, **Tailwind CSS v4**, and **Prisma ORM**.

---

## Features & Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
- **Library:** [React 19](https://react.dev/)
- **Database ORM:** [Prisma v7](https://www.prisma.io/)
- **Database:** PostgreSQL / [Prisma Postgres](https://www.prisma.io/postgres)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) with PostCSS
- **Form Management:** [React Hook Form](https://react-hook-form.com/) & [Zod](https://zod.dev/)
- **UI Components:** [Radix UI](https://www.radix-ui.com/) & [shadcn/ui](https://ui.shadcn.com/)
- **Icons & Theme:** [Lucide React](https://lucide.dev/) & [Next Themes](https://github.com/pacocoursey/next-themes)

---

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js** (v18.x or later recommended)
- **npm** (comes packaged with Node.js)
- **PostgreSQL** database (optional, if you are not using the default Prisma Postgres link)

### 1. Clone the Repository

Clone the project repository using SSH or HTTPS:

```bash
# Clone using SSH (Recommended)
git clone git@github.com:silky-x0/origin.git

# Clone using HTTPS
git clone https://github.com/silky-x0/origin.git

# Navigate into the project directory
cd origin
```

### 2. Install Dependencies

Install all the required npm packages:

```bash
npm install
```

### 3. Environment Variables Configuration

Copy or create a `.env` file in the root directory.

```bash
# Create a .env file from scratch if not present
touch .env
```

Define the connection string for your database. By default, the project is configured to use a local or remote **Prisma Postgres** instance:

```env
DATABASE_URL="your-database-connection-url"
```

> [!NOTE]
> Ensure the connection URL matches the format expected by Prisma (e.g. `postgresql://...` or `prisma+postgres://...`).

### 4. Database Setup & Prisma Generation

Generate the Prisma Client based on the schema and apply the schema to your database.

1. **Generate the custom Prisma Client:**
   ```bash
   npx prisma generate
   ```
   *Note: The generated client will be stored under [src/generated/prisma](file:///home/greed/Downloads/origin/src/generated/prisma) as configured in the schema.*

2. **Push the schema to your database (for local dev setup):**
   ```bash
   npx prisma db push
   ```

### 5. Run the Local Development Server

Start the development server to verify everything works:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the running application.

---

## Project Structure

A quick overview of the key directories in the project:

```text
├── prisma/               # Prisma schema and configuration files
├── src/
│   ├── app/              # Next.js App Router (pages, layout, globals)
│   ├── components/       # Custom React components
│   │   └── ui/           # Reusable shadcn/ui components (buttons, input, dialogue)
│   ├── generated/
│   │   └── prisma/       # Location of generated Prisma Client
│   └── lib/              # Utility functions and library helpers
├── .env                  # Local environment variables configuration
├── package.json          # Dependency definition and build scripts
└── tsconfig.json         # TypeScript compiler configurations
```

---

## Available Commands

| Command | Action |
| :--- | :--- |
| `npm run dev` | Runs the Next.js app in development mode on port 3000. |
| `npm run build` | Builds the production bundle of the application. |
| `npm run start` | Starts the production server after compiling the build. |
| `npm run lint` | Runs ESLint to check for code issues. |
| `npx prisma generate` | Generates the custom Prisma client. |
| `npx prisma db push` | Pushes the schema changes directly to the database. |
| `npx prisma studio` | Opens an interactive UI to view and edit database records. |

---

## Database Design Decisions: ID Generation (CUID vs UUIDv7)

In this project, we utilize `cuid()` (specifically CUID2 via Prisma) as the default primary key generator. However, for a production SQL database under high write volume, **UUIDv7** is the recommended choice. Below is an explanation of the tradeoffs and technical rationale behind this.

### The Index Fragmentation Problem

When using standard B-Tree indexes (which PostgreSQL uses for primary keys), insertion order matters:
- **Sequential IDs (Auto-Increment / Serial):** New rows are always appended to the end of the index. Index pages fill up sequentially, resulting in clean, unfragmented storage and fast writes.
- **Random IDs (UUIDv4 / CUID2):** New rows are inserted at random locations in the index tree. This forces PostgreSQL to constantly split and rebalance index pages, causing **index fragmentation** and slower write performance over time.

### Why UUIDv7 is the Right Choice for Production SQL

UUIDv7 is standardized under the RFC 9562 spec (2024). It combines the best of both worlds:
1. **Timestamp Sorting:** The first 48 bits of a UUIDv7 represent a millisecond timestamp. This guarantees that IDs sort roughly in insertion order, keeping B-Tree indexes sequential and fragmentation near-zero.
2. **Global Uniqueness:** Like UUIDv4, it can be generated safely across distributed services without database coordination.

### Why We Use CUID in This Project

For the scope of this project (and many typical small-to-medium applications), we continue using Prisma's default `cuid()`:
- **Scalability:** At this scale, write volumes are low, and index fragmentation has no observable impact on performance.
- **Prisma Defaults:** Prisma provides out-of-the-box support for `cuid()`, making schema setup simple and clean.
- **Future Migration:** In a high-throughput production environment, we would switch to UUIDv7 natively via Postgres (e.g., using `@default(dbgenerated("uuidv7()"))` in PostgreSQL 17+ or the `pg_uuidv7` extension in older versions).

