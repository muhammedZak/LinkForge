# LinkForge

LinkForge is a full-stack JavaScript application built with React.js for the frontend and Express.js for the backend.

## Tech Stack

- **Frontend:** React.js, JavaScript
- **Backend:** Node.js, Express.js
- **Package manager:** npm

## Project Structure

```text
LinkForge/
|-- client/          # React frontend
|-- server/          # Express backend
`-- README.md
```

> The directory names may differ depending on your local setup. Update the commands below if your frontend or backend uses a different folder name.

## Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) 18 or newer
- npm (included with Node.js)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd LinkForge
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

### 3. Install frontend dependencies

```bash
cd ../client
npm install
```

### 4. Configure environment variables

Create a `.env` file in the `server` directory:

```env
PORT=5000
NODE_ENV=development
```

Add any other values required by the application, such as a database connection string, authentication secret, or external API key. Do not commit `.env` files or secrets to version control.

If the React application needs environment variables, create a `.env` file inside `client` using the prefix required by your build tool, such as `VITE_` for Vite or `REACT_APP_` for Create React App.

### 5. Run the application

Start the Express server in one terminal:

```bash
cd server
npm run dev
```

Start the React development server in another terminal:

```bash
cd client
npm run dev
```

Open the local URL shown by the React development server in your browser.

## Available Scripts

Run these commands from the relevant `client` or `server` directory. The exact scripts depend on each directory's `package.json`.

| Command | Description |
| --- | --- |
| `npm run dev` | Starts a development server |
| `npm start` | Starts the application |
| `npm run build` | Creates a production frontend build |
| `npm test` | Runs the test suite |

## API

The Express API is typically available at:

```text
http://localhost:5000/api
```

Document the application's endpoints here as they are added.

## Production Build

Build the React frontend with:

```bash
cd client
npm run build
```

Configure the Express server or your hosting provider to serve the generated frontend assets and set all required production environment variables.

## Contributing

1. Create a new branch for your change.
2. Make and test your changes.
3. Commit with a clear message.
4. Open a pull request.

## License

Add the project's license here.
