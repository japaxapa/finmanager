# Finance Tracker

A full-stack personal finance management application built with Next.js, TypeScript, and Supabase. The project is designed as a portfolio application and demonstrates feature-based frontend architecture, authenticated data access, form validation, server-state management, and financial data visualization.

The application includes a public landing page and authenticated sections for a financial dashboard, accounts, categories, and transactions.

## Features

### Authentication and profiles

- Supabase email/password sign-in and registration.
- Password recovery email and password update flows.
- Email confirmation callback route.
- Profile creation for newly registered users.
- Session refresh using Next.js request proxy and Supabase SSR cookies.
- Redirect unauthenticated users from protected routes to the login page.

### Dashboard

- Summary cards for total balance, monthly income, monthly expenses, and savings.
- Six-month account metrics history.
- Line chart for financial history.
- Pie chart for monthly expenses by category.
- Recent transactions preview with a link to the full transaction list.
- New transaction action from the dashboard.

### Accounts

- Create, edit, and delete financial accounts.
- Account name, type, initial balance, icon, and color.
- Account cards and table display.
- Summary metrics for net worth, active accounts, and open invoices.
- Current account balances retrieved through the Supabase \`accounts_with_balance\` view.

### Categories

- Separate income and expense category views.
- Create, edit, and delete categories.
- Category name, icon, color, and budget goal.
- Category progress cards with budget status presentation.

### Transactions

- Create, edit, and delete income and expense transactions.
- Associate transactions with an account and optionally a category.
- Store title, amount, transaction date, and description.
- Filter transactions by type and category.
- Search transactions by title.
- Paginated transaction list.
- Summary cards for balance, income, and expenses.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Framework | Next.js 16, React 19 |
| Language | TypeScript 5 |
| Database and authentication | Supabase, PostgreSQL, \`@supabase/ssr\`, \`@supabase/supabase-js\` |
| Server state | TanStack Query 5 |
| Forms and validation | React Hook Form, Zod, \`@hookform/resolvers\` |
| UI | Material UI 9, Emotion |
| Charts | Recharts 3 |
| HTTP client | Axios |
| Notifications | React Hot Toast |
| Styling utilities | Tailwind CSS 4, \`clsx\`, \`tailwind-merge\` |
| Tooling | pnpm, ESLint, Prettier, Husky, lint-staged |

## Architecture

The application uses the Next.js App Router for routing and a feature-based structure for business domains.

- **\`app/\`** contains route entry points and the root layout.
- **\`features/\`** groups components and forms by business domain.
- **\`providers/\`** configures application-wide theme, notifications, and React Query.
- **\`shared/\`** contains reusable UI, hooks, Supabase types and clients, services, schemas, and utilities.

Data access is organized into service functions. TanStack Query hooks call these services and invalidate related queries after mutations. Supabase is used directly by the frontend service layer, with user identity obtained from the active Supabase session.

## Getting Started

### Requirements

- Node.js compatible with the installed Next.js version
- pnpm
- A Supabase project with the expected database schema, views, and RPC functions

### Installation

Clone the repository and install dependencies:

\`\`\`bash
git clone https://github.com/japaxapa/finmanager.git
cd finmanager
pnpm install
\`\`\`

### Environment variables

Create a \`.env.local\` file in the project root and configure:

\`\`\`env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
\`\`\`

The application expects Supabase tables and database objects represented by the generated types, including \`profiles\`, \`accounts\`, \`categories\`, \`transactions\`, the \`accounts_with_balance\` and \`category_expenses_monthly\` views, and the dashboard RPC functions.

Configure the Supabase authentication redirect URLs for the local and deployed environments. The current sign-up form uses \`http://localhost:3000\` as its email redirect URL, so this needs to be changed for a deployed environment.

### Development

\`\`\`bash
pnpm dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000).

### Production build

\`\`\`bash
pnpm build
pnpm start
\`\`\`

### Code quality

\`\`\`bash
pnpm lint
pnpm format:check
\`\`\`

The repository also includes \`lint:fix\` and \`format\` scripts. Husky and lint-staged are configured in the package manifest.

## Project Structure

\`\`\`text
finmanager/
├── app/
│   ├── accounts/
│   │   └── page.tsx
│   ├── auth/
│   │   ├── confirm/
│   │   ├── create-profile/
│   │   ├── error/
│   │   ├── forgot-password/
│   │   ├── login/
│   │   ├── sign-up/
│   │   ├── sign-up-success/
│   │   └── update-password/
│   ├── categories/
│   │   └── page.tsx
│   ├── dashboard/
│   │   └── page.tsx
│   ├── transactions/
│   │   └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── features/
│   ├── accounts/             # Account cards, tables, metrics, and forms
│   ├── auth/                 # Authentication and profile forms
│   ├── categories/           # Category cards, forms, and management
│   ├── dashboard/            # Dashboard metrics, charts, and recent activity
│   ├── home/                 # Landing page sections
│   └── transactions/         # Transaction list, forms, metrics, and modals
├── providers/
│   ├── AppProvider.tsx
│   ├── AppThemeProvider.tsx
│   └── QueryProvider.tsx
├── shared/
│   ├── components/
│   │   ├── Layout/
│   │   └── UI/
│   ├── constants/
│   ├── hooks/
│   ├── lib/
│   │   ├── mock/
│   │   ├── schemas/
│   │   ├── supabase/
│   │   │   ├── proxy.ts
│   │   │   └── types/
│   │   ├── toaster.tsx
│   │   ├── tsquery.ts
│   │   └── utils.ts
│   ├── services/
│   └── utils/
├── proxy.ts
├── next.config.ts
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
\`\`\`

## Current Scope and Limitations

The repository contains working application flows, but some areas still need refinement:

- **Category budget progress is not connected to actual spending yet.** The category cards currently receive \`transactionCount={0}\` and \`currentSpending={0}\`, so their progress and over-budget indicators do not reflect real transaction data.
- **The transaction summary service retrieves all transactions** and calculates totals in the browser rather than using a filtered database aggregate or RPC. This may become inefficient as transaction history grows.
- **The sign-up email redirect is hard-coded to localhost.** It needs environment-aware configuration before deployment.
- **The root layout metadata still uses the default Create Next App title and description.**
- **Some service functions have inconsistent error handling.** For example, the category deletion service does not check the Supabase error result before returning success.
- **The generated TypeScript database types describe the expected Supabase schema, views, and RPC functions; they do not prove those objects are deployed or configured in a particular Supabase project.**
- **No automated test files or test script were identified** in the reviewed repository configuration and source paths.
- A production deployment requires a configured Supabase project, appropriate row-level security policies, and valid authentication redirect settings.

## What This Project Demonstrates

- Building a multi-page application with the Next.js App Router.
- Organizing a frontend using feature-based architecture.
- Integrating Supabase authentication and PostgreSQL data access.
- Managing authenticated sessions with Supabase SSR and Next.js request proxy.
- Building reusable CRUD flows for accounts, categories, and transactions.
- Managing server state and cache invalidation with TanStack Query.
- Building validated forms with React Hook Form and Zod.
- Presenting financial summaries and trends with Recharts.
- Maintaining shared UI components, providers, hooks, services, and TypeScript database types.

## Future Improvements

Potential extensions include recurring transactions, savings goals, budget planning with live category spending, CSV import/export, and additional financial reports.

---

Built by Mario Kawakita as a portfolio project.
