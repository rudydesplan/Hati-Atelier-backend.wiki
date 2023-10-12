                                               Welcome to the Hati-Atelier-backend wiki!

# Machettes Editions API

## Overview

This project aims to provide a secure and robust API for managing a library of books, with role-based user access control.

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
  - [Initialize the Project](#initialize-the-project)
  - [Logging with Winston](#logging-with-winston)
  - [Data Models](#data-models)
  - [API Endpoints](#api-endpoints)
- [Error Handling](#error-handling)
- [Testing](#testing)
- [Bonus: Front-End](#bonus-front-end)

## Requirements

- Node.js
- MongoDB
- npm

## Installation

Clone the repository  :

```bash
git clone https://github.com/rudydesplan/Hati-Atelier-backend.git
cd Hati-Atelier-backend
```

Install the necessary npm packages:

```bash
npm install express winston mongoose jsonwebtoken dotenv jest supertest bcrypt
```

This will install the required packages that the project depends on:

`express`: Web framework for Node.js

`winston`: Logging library

`mongoose`: MongoDB object data modeling (ODM) library

`jsonwebtoken`: JSON Web Token implementation

`dotenv`: Environment variable loader

`jest`: Testing framework

`supertest`: HTTP assertion library

`bcrypt` : 


## Usage

### Initialize the Project 

Create a `.env` file and specify the MongoDB URI and JWT secret:

```bash
MONGO_URI=your_mongo_uri
JWT_SECRET=your_secret
BCRYPT_SALT_ROUNDS=10
```
Run the server:

```bash
npm start
```

### Logging with Winston

All logs are recorded in `logs.txt` in the root directory. The log types include information, warnings, and errors.

### Data Models`

- User: Includes `username`, `password`, and `role` (either 'admin' or 'user').

- Book: Includes `title`, `author`, `pages`, `genre`, `published`, and `userId`.

### API Endpoints

- User Registration and Login

`POST /users/register` : Register a new user

`POST /users/login` : Log in and receive a JWT token

- Books

`POST /books` : Add a new book (Admin only)

`GET /books` : Retrieve all books (Authenticated users)

`GET /books/:id` : Retrieve a specific book (Authenticated users)

`DELETE /books/:id` : Delete a book (Admin only)

## Error Handling

The API has a robust error-handling mechanism. All errors are logged using Winston and responses are structured for clarity.

## Testing

To run tests:

```bash
npm test
```

## Bonus: Front-End

A simple front-end can be built using the technology of your choice to interact with this API.
