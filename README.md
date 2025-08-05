# YummyGo

YummyGo is a full-stack food delivery application with separate frontend, backend, and admin panels.

## Project Structure

- `frontend/` - Customer-facing web app
- `backend/` - Node.js/Express API server
- `admin/` - Admin dashboard

## Getting Started

### 1. Clone the repository
```bash
# Already done if you're reading this locally
```

### 2. Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `backend` directory with the following content:
   ```env
   MONGO_URL=mongodb+srv://<username>:<password>@cluster0.cxgqsai.mongodb.net/fooddelivery
   ```
   Replace `<username>` and `<password>` with your MongoDB credentials.
4. Start the backend server:
   ```bash
   npm start
   ```

### 3. Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend app:
   ```bash
   npm run dev
   ```

### 4. Admin Panel Setup
1. Navigate to the admin directory:
   ```bash
   cd ../admin
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the admin app:
   ```bash
   npm run dev
   ```

## Notes
- The backend uses the `MONGO_URL` environment variable for the database connection.
- Make sure MongoDB is accessible from your environment.
- Each app (frontend, backend, admin) runs independently and may use different ports. 