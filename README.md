# My Shop — Multi-Role E-Commerce Platform

My Shop is a Next.js e-commerce application with role-specific workflows for buyers, sellers, admins, and super admins. It includes product catalog management, order assignment, and seller fulfillment workflows backed by a relational database.

**Repository:** https://github.com/Ridabatool512/my-shop  
**Deployment:** https://my-shop-ten-sigma.vercel.app

## Key workflows

### Buyer
- Register and sign in through the public authentication flow.
- Browse the product catalog populated from the database.
- Explore product categories and product details.

### Seller
- Access a seller dashboard after authentication.
- View only order assignments associated with the signed-in seller.
- Pick up pending assignments and complete assigned work.

### Admin
- Use the staff-access flow to sign in with an administrator account.
- Review orders and seller information.
- Assign pending orders to eligible seller accounts.
- Review the 20% profit calculation preview during assignment.

### Super admin
- Manage buyer, seller, and administrator directories.
- Create managed admin accounts.
- Review order-assignment activity.

## Order assignment design

The assignment workflow is designed around role and ownership checks:

1. An admin selects a pending order and chooses a seller.
2. The entered price is used to calculate a 20% profit preview.
3. The API recalculates and persists the assignment values.
4. Assignment creation and the order status transition to `ASSIGNED` are committed together in a database transaction.
5. A seller can act only on assignments associated with their own account.

Public registration is limited to buyer and seller roles. Admin accounts are created through the super-admin workflow rather than self-selected during signup.

## Technology

- **Application:** Next.js, React, TypeScript
- **Database access:** Prisma ORM
- **Database:** PostgreSQL (Neon)
- **Authentication:** NextAuth-based authentication
- **Deployment:** Vercel

> Confirm the exact package versions and authentication configuration against the current lockfile and environment before reproducing the deployment.

## Local development

### Prerequisites

- Node.js and npm
- A PostgreSQL database
- Git

### 1. Clone the repository

```powershell
git clone https://github.com/Ridabatool512/my-shop.git
cd my-shop
npm install
```

### 2. Configure environment variables

Create a local `.env` file and configure the database connection and authentication secret required by the application. Keep credentials private and never commit the file.

Typical configuration includes:

```env
DATABASE_URL="your_postgresql_connection_string"
AUTH_SECRET="your_long_random_secret"
```

Use the variable names expected by the current Prisma and authentication configuration in the repository. If the project uses a separate direct database URL for migrations, configure that as well.

### 3. Apply the database schema

After configuring the database:

```powershell
npx prisma migrate deploy
```

### 4. Seed sample catalog data

```powershell
npx prisma db seed
```

The seed data includes example products across several catalog categories. Listed prices are illustrative PKR estimates, not live market prices.

### 5. Start the development server

```powershell
npm run dev
```

Open the local address printed by Next.js, typically `http://localhost:3000`.

## Important implementation notes

- Admin accounts must be created through the super-admin workflow.
- The application expects the database schema to be migrated before administrator creation and order assignment are used.
- Keep database credentials and authentication secrets in environment variables.
- Seed product prices are sample data and should be verified before any real commercial use.

## Author

**Rida Batool**  
[GitHub](https://github.com/Ridabatool512) · [LinkedIn](https://www.linkedin.com/in/ridabatooldev/)
