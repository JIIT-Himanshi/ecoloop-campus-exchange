# EcoLoop - Campus Resource Exchange

EcoLoop is a full-stack campus marketplace that helps students buy, sell,
share, or exchange useful items such as books, electronics, and stationery.
The project promotes affordable resource sharing and reduces campus waste.

## Live Link

[https://ecoloop-campus-exchange.vercel.app/](https://ecoloop-campus-exchange.vercel.app/)

## Key Features

- Student registration and login
- Create, view, edit, and delete listings
- Search and filter available resources
- Send resource requests
- Maintain wishlist and view transactions
- Receive notifications and earn eco points
- Update profiles and submit reports
- Admin dashboard for users, listings, and reports

## System Overview

```text
React (Vercel) --> Express API (Render) --> MongoDB
                                     |
                                     --> Cloudinary Images
```

## Technologies Used

- Frontend: React and Vite
- Backend: Node.js and Express
- Database: MongoDB and Mongoose
- Authentication: JWT
- Image Upload: Cloudinary
- Deployment: Vercel and Render

## Project Structure

```text
client/      # React frontend
server/      # Express backend
render.yaml  # Render configuration
README.md
```

## Running the Project Locally

### 1. Clone the project

```powershell
git clone https://github.com/JIIT-Himanshi/ecoloop-campus-exchange.git
cd ecoloop-campus-exchange
```

### 2. Start the backend

```powershell
cd server
npm install
npm start
```

Create `server/.env` and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

The backend runs at `http://localhost:5000`.

### 3. Start the frontend

```powershell
cd client
npm install
npm run dev
```

Create `client/.env.local` and add:

```env
VITE_API_URL=http://localhost:5000/api
```

The frontend runs at `http://localhost:5173`.

## Deployment

### Render Backend

1. Create a Render Blueprint using the GitHub repository.
2. Set `MONGO_URI` to the MongoDB Atlas connection string.
3. Set `CLIENT_URL` to `https://ecoloop-campus-exchange.vercel.app`.
4. Deploy the backend and verify `/api/health`.

### Vercel Frontend

1. Import the repository into Vercel.
2. Set the root directory to `client`.
3. Add `VITE_API_URL` as `https://your-render-service.onrender.com/api`.
4. Deploy the frontend.

## Testing

```powershell
cd server
npm test

cd client
npm run build
```
