# Online Food Delivery System

## Overview

The Online Food Delivery System is a full-stack web application developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js). It provides an online platform where users can browse food items, add products to their cart, and place food orders.

The project consists of three independent modules: a user-facing frontend, a backend server, and an admin dashboard. The backend manages application logic, API requests, and database operations, while MongoDB stores application data. Cloudinary is integrated for cloud-based image uploading and storage.

## Key Features

### User Frontend
- Browse available food items and menu categories.
- View food details and pricing.
- Add and remove food items from the shopping cart.
- Manage cart quantities and order details.
- Place food orders.
- User-friendly and responsive interface.

### Admin Dashboard
- Add new food items to the menu.
- Upload and manage food images.
- View and manage available food items.
- Monitor customer orders.
- Update order statuses.
- Manage food delivery operations.

### Backend
- RESTful API development using Node.js and Express.js.
- MongoDB database integration.
- User and food data management.
- Order processing and management.
- API communication between frontend and admin applications.
- Cloudinary integration for image uploads and storage.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Image Storage | Cloudinary |
| Architecture | MERN Stack |
| API | REST APIs |
| Package Manager | npm |
| Development Tools | VS Code, Git, GitHub |

## Project Structure

```text
Online-Food-Delivery-System/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── package.json
│   └── index.html
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
├── admin/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── package.json
│   └── index.html
│
└── README.md
```

*Note: The folder structure above is illustrative. Actual filenames and subfolders may differ depending on your implementation.*

## Prerequisites

Before running the project, make sure you have installed:

- Node.js (LTS version recommended)
- npm (Node Package Manager)
- MongoDB (local installation or MongoDB Atlas account)
- Cloudinary account
- Git
- Visual Studio Code

## Installation and Setup

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone <your-github-repository-url>
```

Navigate into the project directory:

```bash
cd Online-Food-Delivery-System
```

### Step 2: Backend Setup

The backend handles API requests, database connectivity, business logic, order management, and Cloudinary integration.

Open a new terminal and navigate to the backend directory:

```bash
cd backend
```

Install the required dependencies:

```bash
npm install
```

#### Configure Environment Variables

Create a `.env` file inside the backend directory.

Add the required configuration:

```env
PORT=4000

MONGODB_URI=your_mongodb_connection_string

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Replace the placeholder values with your actual MongoDB and Cloudinary credentials.

#### Start the Backend Server

Run the following command:

```bash
npm start
```

If your backend uses a development script with Nodemon, you can alternatively run:

```bash
npm run server
```

The backend server will start on the configured port, for example:

```text
http://localhost:4000
```

Keep this terminal running.

### Step 3: Frontend Setup

The frontend provides the user interface for browsing food items, managing the shopping cart, and placing orders.

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

#### Start the Frontend Application

For a Vite-based React application:

```bash
npm run dev
```

For a Create React App-based application:

```bash
npm start
```

The frontend will typically run at:

```text
http://localhost:5173
```

For Create React App, the default address is usually:

```text
http://localhost:3000
```

Keep this terminal running.

### Step 4: Admin Dashboard Setup

The admin dashboard allows administrators to manage food products, images, and customer orders.

Open another terminal and navigate to the admin directory:

```bash
cd admin
```

Install the required dependencies:

```bash
npm install
```

#### Start the Admin Application

For a Vite-based React application:

```bash
npm run dev
```

For a Create React App-based application:

```bash
npm start
```

The admin dashboard will typically run at:

```text
http://localhost:5174
```

The actual port depends on your configuration.

Keep this terminal running.

## Running the Complete Application

To run the entire project locally, open three separate terminals in VS Code.

**Terminal 1: Backend**

```bash
cd backend
npm install
npm start
```

**Terminal 2: Frontend**

```bash
cd frontend
npm install
npm run dev
```

**Terminal 3: Admin**

```bash
cd admin
npm install
npm run dev
```

Once all three applications are running, access them through their respective local URLs.

| Application | Example URL |
|---|---|
| Backend API | http://localhost:4000 |
| User Frontend | http://localhost:5173 |
| Admin Dashboard | http://localhost:5174 |

*The URLs and commands above are examples. Your actual ports and npm scripts depend on your project configuration.*

## Database Configuration

MongoDB is used to store and manage application data, including:

- Food item details
- Product categories
- User information
- Shopping cart data (if persisted)
- Customer order information

The application connects to MongoDB using the connection string configured in the backend `.env` file.

## Cloudinary Integration

Cloudinary is integrated to provide cloud-based image storage and management.

Key functionality includes:

- Uploading food item images.
- Storing images in the cloud.
- Generating image URLs.
- Retrieving uploaded images for display in the frontend.
- Managing image assets through Cloudinary.

Cloudinary credentials are configured through backend environment variables to keep sensitive API information private.

## API Architecture

The backend exposes RESTful APIs that enable communication between the frontend, admin dashboard, and database.

Typical API operations include:

- Fetching available food items.
- Adding and managing food products.
- Uploading food images.
- Processing customer orders.
- Retrieving order information.
- Updating order statuses.

The exact API endpoints depend on the backend route implementation.

## Troubleshooting

**1. npm start does not work**

Check the `scripts` section inside the corresponding `package.json`. Make sure a `start` script is configured.

**2. MongoDB connection error**

Verify the MongoDB connection string in the backend `.env` file and ensure the database is accessible.

**3. Cloudinary upload error**

Check the Cloudinary cloud name, API key, and API secret.

**4. Frontend cannot communicate with backend**

Verify that the backend server is running and that the API base URL and CORS configuration are correct.

**5. Port already in use**

Change the application port or stop the process currently using that port.

## Future Enhancements

- Integration of online payment gateways.
- Real-time order tracking.
- Delivery partner management.
- Customer reviews and ratings.
- Advanced food search and filtering.
- Improved order analytics and reporting.
- Enhanced authentication and authorization.

## Learning Outcomes

- Full-stack web application development using the MERN stack.
- RESTful API development and integration.
- React component-based architecture.
- MongoDB database design and CRUD operations.
- Backend development using Node.js and Express.js.
- Cloud image storage using Cloudinary.
- Managing multiple applications within a single project.

## Author

Developed as a full-stack web development project to demonstrate practical knowledge of MERN stack development, REST API integration, database management, and cloud-based image storage.
