# Restaurant Ordering

Restaurant Ordering is a web app that demonstrates the flow from browsing a restaurant menu to placing an order and tracking it in the kitchen. It also includes a settings area where you can manage the menu and decide what’s available to order.

**[Try the live demo](https://restaurant-ordering.plutform.com/)**

## Explore the app

| Page | What you can do |
| --- | --- |
| **Menu** | Browse dishes by category, search by name, and add items to your cart. |
| **Cart** | Adjust quantities, leave a note for the kitchen, apply a discount, and confirm your order. The server checks current prices and availability before placing it. |
| **Orders** | View order details and status history, then move an order from **Placed** to **Preparing**, **Ready**, and **Completed**. |
| **Settings** | Create and edit dishes and categories, update prices, and manage availability. |

To see live updates, place a sample order, then open **Orders** in a second tab. Change the order’s status there and watch it update on the original order page.

The hosted demo is shared. Anyone can see demo orders, edit the menu, and change order statuses. Use sample information in kitchen notes. No sign-in or payment is required.

## Run it locally

With Docker and Docker Compose running, execute this from the repository root.

```sh
docker compose up --build
```

Open [http://localhost:8080](http://localhost:8080). On the first run, the app creates its SQLite database and loads a sample menu.

For local development, use **Node.js 24.22.0** and **pnpm 12.14.0**.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [http://127.0.0.1:4200](http://127.0.0.1:4200). Run `pnpm check` for linting, strict type checks, frontend and backend unit tests, shared contract tests, and both production builds.

## Built with

The frontend uses Angular and Angular Material. An Express API stores menu and order data in SQLite through Drizzle, and Socket.IO keeps open views up to date. Nx manages the frontend, backend, and shared contracts in one workspace.

## Documentation

- [Development and operations guide](docs/development-guide.md) covers Docker, database setup, test commands, and a more detailed two-browser walkthrough.
- [Architecture](docs/architecture.md) explains how the app is organized.
- [API reference](docs/api-reference.md) documents the endpoints, realtime events, and database tables.
- [Project documentation](docs/README.md) links to the original assignment, implementation plan, and task records.
