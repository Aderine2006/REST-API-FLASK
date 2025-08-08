# REST-API-FLASK
Build an REST ( Representational state Transfer ) API Using Python Flask

# Flask REST API – User Management

A simple RESTful API built using Python Flask that allows basic CRUD (Create, Read, Update, Delete) operations for user data.


Features:

* Built with Python Flask
* Manage users in memory (id, name, email)
* REST API with GET, POST, PUT, DELETE routes
* Testable with Postman or Curl
* Easy to set up with requirements.txt

Tech Stack:

* Python 3
* Flask
* Tested with: Postman

Project Structure:

* app.py              → Main Flask application
* requirements.txt    → Dependency list

Setup Instructions:

1. Clone the repository
   git clone [https://github.com/your-username/flask\_rest\_api.git](https://github.com/your-username/flask_rest_api.git)
   cd flask\_rest\_api

2. Install dependencies
   pip install -r requirements.txt

3. Run the Flask app
   python app.py

4. Open your browser or Postman and access the API:
   [http://localhost:5000/users](http://localhost:5000/users)

API Endpoints:

GET     /users            → Get all users
GET     /users/<id>       → Get user by ID
POST    /users            → Create new user
PUT     /users/<id>       → Update existing user
DELETE  /users/<id>       → Delete user by ID


Sample Curl Commands ( If you test using the curl ):

# Create a user

curl -X POST [http://localhost:5000/users](http://localhost:5000/users) -H "Content-Type: application/json" -d "{"name": "Charlie", "email": "[charlie@example.com](mailto:charlie@example.com)"}"

# Get all users

curl [http://localhost:5000/users](http://localhost:5000/users)

# Get a user by ID

curl [http://localhost:5000/users/1](http://localhost:5000/users/1)

# Update a user

curl -X PUT [http://localhost:5000/users/1](http://localhost:5000/users/1) -H "Content-Type: application/json" -d "{"email": "[newalice@example.com](mailto:newalice@example.com)"}"

# Delete a user

curl -X DELETE [http://localhost:5000/users/2](http://localhost:5000/users/2)


Notes:

* This app uses in-memory storage. Data will reset when the server restarts.
* You can connect this API to a real database like SQLite, PostgreSQL or MongoDB.


License:
MIT License – free to use and modify.


Author:
Built by Aderine Perez – linkedIn link: https://www.linkedin.com/in/aderine-perez ( Feel free to connect )

