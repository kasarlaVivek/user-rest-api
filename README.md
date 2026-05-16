# User REST API

This project is a robust backend service for managing user data, providing a set of RESTful endpoints for CRUD operations. It is built with Node.js, Express, and MongoDB to ensure high performance and scalability.

## Technology Stack

- Node.js: JavaScript runtime environment.
- Express.js: Fast and minimalist web framework for Node.js.
- MongoDB: NoSQL database for flexible data storage.
- Mongoose: ODM library for MongoDB and Node.js.
- CORS: Middleware to enable Cross-Origin Resource Sharing.
- Dotenv: Module to load environment variables from a .env file.

## Project Flow

The application follows a structured approach to handle data and requests efficiently:

1. Server Initialization:
   - The application starts through server.js.
   - It loads environment variables and initializes core middlewares like CORS and express.json.
   - A connection to the MongoDB database is established using the URI from the environment configuration.

2. Routing Strategy:
   - Requests are routed to specific handlers based on their path.
   - The /user-api path is delegated to the userApi.js module, which contains the logic for user-related operations.
   - A root route ("/") provides basic server information and available endpoints.

3. Data Modeling and Validation:
   - Mongoose models (specifically the User model) define the structure of the data.
   - Built-in validation ensures that all incoming data meets the required standards before being persisted in the database.

4. API Interactions:
   - The API supports standard HTTP methods (GET, POST, PUT, PATCH, DELETE) for interacting with user resources.
   - Each endpoint communicates with the MongoDB database to perform the requested operation and returns a structured JSON response.

5. Centralized Error Handling:
   - A dedicated middleware catches errors from across the application.
   - It provides clear and consistent error responses, handling specific cases like validation failures, invalid IDs, and duplicate entries.

## Development Setup

Follow these steps to set up the project on your local machine:

### Prerequisites

- Node.js (v14 or higher recommended)
- MongoDB (local instance or Atlas connection string)
- npm (Node Package Manager)

### Installation

1. Clone or download the project files.
2. Open a terminal in the project directory:
   cd user-rest-api
3. Install the required dependencies:
   npm install

### Configuration

Create a .env file in the root directory and add the following variables:

DB_URL=your_mongodb_connection_string
PORT=3000

Replace your_mongodb_connection_string with your actual MongoDB URI.

### Running the Application

To start the server, run:
node server.js

The server will start listening on the port specified in your .env file. You should see a "Db connected successfully" message in the terminal.

## API Endpoints

- GET /user-api/users: Retrieve all users.
- GET /user-api/user/:id: Retrieve a single user by ID.
- POST /user-api/user: Create a new user.
- PUT /user-api/user/:id: Update an existing user.
- DELETE /user-api/user/:id: Delete a user.
- PATCH /user-api/user/:id: Partially update a user (e.g., status).
