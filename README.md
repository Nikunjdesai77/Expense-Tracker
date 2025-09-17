# Expense Tracker Application

A web-based expense tracking application to help you monitor spending, manage categories, and visualize financial data.

## Features

- User authentication (email/password and demo login)
- Create, read, update, and delete transactions (income & expenses)
- Manage custom categories with optional budget limits
- Dynamic summary cards: total income, total expenses, and current balance
- Interactive charts (doughnut, bar, and pie) powered by Chart.js
- Configurable thresholds & notifications for high expenses and budget limits
- Responsive single-page frontend served from the `public/` directory

## Technology Stack

- Frontend: HTML, CSS, JavaScript, Chart.js
- Backend: Node.js, Express, MongoDB, Mongoose
- Authentication: JSON Web Tokens (JWT)
- Styling: Custom CSS with CSS variables
- CI: GitHub Actions (proof-html & auto-assign workflows)

## Prerequisites

- Node.js v14+ and npm
- MongoDB instance (local or hosted)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Nikunjdesai77/Expense-Tracker.git
   cd Expense-Tracker
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the project root with the following variables:
   ```ini
   MONGO_URI=<your MongoDB connection string>
   JWT_SECRET=<your JWT secret key>
   PORT=5000  # optional, defaults to 5000
   ```

## Running the Application

- Development mode (with hot-reload):
  ```bash
  npm run dev
  ```

- Production mode:
  ```bash
  npm start
  ```

The server will start on `http://localhost:5000` by default and serve the frontend from the `public/` folder.

## API Endpoints

### Authentication

- `POST /api/auth/login`
  - Body: `{ email, password }`
  - Returns: `{ token, user }`

- `POST /api/auth/demo`
  - Returns a demo user session: `{ token, user }`

### Transactions (Protected)

- `GET /api/transactions`
- `POST /api/transactions`  – Create a new transaction
- `GET /api/transactions/:id`  – Fetch a single transaction
- `PUT /api/transactions/:id`  – Update a transaction
- `DELETE /api/transactions/:id`  – Delete a transaction

### Categories (Protected)

- `GET /api/categories`
- `POST /api/categories`  – Add a new category
- `GET /api/categories/:id`
- `PUT /api/categories/:id`
- `DELETE /api/categories/:id`

### Settings (Protected)

- `GET /api/settings`
- `POST /api/settings`  – Save user-specific notification and threshold settings

> **Note**: Pass the JWT token in the `Authorization` header as `Bearer <token>` for all protected routes.

## Frontend Usage

- Open your browser and navigate to `http://localhost:5000`.
- You can sign up or use the **Try Demo** button to work with sample data.
- Navigate through Dashboard, Reports, and Categories tabs to view and manage your data.

## Environment & Configuration

- Static assets are served from `public/`
- MongoDB connection is managed in `config/db.js`
- API routes are defined under `routes/`
- Controllers implement the business logic in `controllers/`
- Middleware for authentication and error handling in `middlewares/`

## GitHub Actions

- **proof-html.yml**: Validates HTML output in the `public/` directory
- **auto-assign.yml**: Automatically assigns reviewers and labels

## .gitignore

Ensure the following are ignored:
```
/node_modules
.env
```

## License

This project is licensed under the ISC License. See the [LICENSE](LICENSE) file for details.
