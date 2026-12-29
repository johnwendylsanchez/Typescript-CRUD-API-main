# TypeScript CRUD API

A backend REST API built with **TypeScript** and **Node.js** that supports CRUD operations (`GET`, `POST`, `PUT`, `DELETE`). Endpoints can be tested locally with **Postman** or **cURL**.

## Features

- **CRUD endpoints:** `GET`, `POST`, `PUT` and `DELETE`
- **TypeScript setup:** source code in `src/`, compiled using `tsconfig.json`
- **External configuration:** settings stored in `config.json`
- **Development script:** `npm run start:dev` for local development

## Tech Stack

| Part | Technology |
|------|------------|
| Language | TypeScript |
| Runtime and package manager | Node.js and npm |
| API testing | Postman or cURL |

See `package.json` for the framework and database packages.

## Project Structure

```text
typescript-crud-api/
├── src/                # Source code
├── config.json         # Application configuration
├── tsconfig.json       # TypeScript compiler settings
├── package.json        # Dependencies and scripts
├── package-lock.json   # Locked dependency versions
└── README.md           # Documentation
```

## Setup and Running

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd typescript-crud-api
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run start:dev
   ```
4. Test the endpoints with Postman or cURL. Check the terminal output or `config.json` for the port.
