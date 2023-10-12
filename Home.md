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

Clone the repository and install the necessary npm packages:

```bash
git clone https://github.com/rudydesplan/Hati-Atelier-backend.git
cd Hati-Atelier-backend
npm install
```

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

## Error Handling

The API has a robust error-handling mechanism. All errors are logged using Winston and responses are structured for clarity.

## Testing

To run tests:

```bash
npm test
```

## Bonus: Front-End

A simple front-end can be built using the technology of your choice to interact with this API.
