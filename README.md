JSON Server Backend – User Management API


📌 Overview

This repository contains a mock REST API built using JSON Server to support the React User Management CRUD application.

The backend provides persistent CRUD operations for user data and is deployed as a standalone service.

🔌 API Base URL
https://react-crud-json-server-ljgs.onrender.com

📂 Available Resource
Users
/users

🔁 Supported API Endpoints
Method	Endpoint	Description
GET	/users	Fetch all users
POST	/users	Create a new user
PUT	/users/:id	Update an existing user
DELETE	/users/:id	Delete a user
🧾 Sample User Object
{
  "id": "1",
  "firstName": "Madhuri",
  "lastName": "Sonawane",
  "email": "example@gmail.com",
  "phone": "+919876543210"
}

🛠️ Tech Stack

Backend Framework: JSON Server

Runtime: Node.js

Hosting Platform: Render

⚙️ Local Setup Instructions
git clone https://github.com/Madhuri-Sonawane/react-crud-json-server
cd react-crud-json-server
npm install
npm start


The server will run at:

http://localhost:10000

🚀 Deployment

This backend is deployed on Render as a Node Web Service.

Start command:

npm start


The server listens on:

/users

📌 Design Notes

JSON Server is used for simplicity and rapid development

Backend is stateless and easily replaceable

Designed to support frontend development and testing

👤 Author

Madhuri Rajendra Sonawane
