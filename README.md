# Inventory REST API

A simple REST API built with Node.js, Express, and MongoDB (Mongoose) for managing product inventory. Supports creating, reading, updating, and deleting products.

## Tech Stack

- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/) – web framework
- [Mongoose](https://mongoosejs.com/) – MongoDB object modeling
- [body-parser](https://www.npmjs.com/package/body-parser) – request body parsing
- [cors](https://www.npmjs.com/package/cors) – cross-origin resource sharing

## Project Structure

```
.
├── app.js              # App entry point, DB connection, server startup
├── models/
│   └── product.js      # Mongoose schema/model for Product
├── routes/
│   └── index.js        # Product CRUD routes
├── package.json
└── package-lock.json
```

## Prerequisites

- Node.js installed
- A running MongoDB instance (local or remote)

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Make sure MongoDB is running. By default the app connects to:

   ```
   mongodb://localhost:27017/Inventory
   ```

3. Start the server:

   ```bash
   node app.js
   ```

   The server starts on `PORT` from the environment, or `5000` by default.

## Product Model

Each product has the following fields:

| Field       | Type   | Required | Notes                     |
|-------------|--------|----------|----------------------------|
| name        | String | Yes      |                            |
| description | String | Yes      |                            |
| price       | Number | Yes      |                            |
| category    | String | Yes      |                            |
| Date        | Date   | No       | Defaults to creation time  |

## API Endpoints

Base URL: `http://localhost:5000`

### Create a product
`POST /addproduct`

Request body:
```json
{
  "name": "Wireless Mouse",
  "description": "Ergonomic wireless mouse",
  "price": 25.99,
  "category": "Electronics"
}
```

### Get all products
`GET /readAllProducts`

Returns an array of all products in the database.

### Update a product
`PUT /update/:id`

Request body: any subset of product fields to update.

### Delete a product
`DELETE /delete/:id`

Deletes the product with the given ID.

## Notes

- There is no automated test suite yet (`npm test` is a placeholder).
- No `.env`/config file is used — the MongoDB URI and port are set directly in `app.js` / via the `PORT` environment variable.
