# Open Source API Testing Tool Application

A simple open-source web application for testing APIs with request configuration, execution, and response inspection.

## Structure

- `client/` - React + Vite frontend
- `server/` - Express backend API proxy

## Setup

1. Install dependencies:

```bash
npm install
npm install --workspace=client
npm install --workspace=server
```

2. Run in development:

```bash
npm run dev
```

3. Build the frontend:

```bash
npm run build
```

4. Start the server:

```bash
npm start
```

## Features

- Send API requests to any endpoint
- Select HTTP method
- Add custom JSON headers and request body
- Use authentication helpers for Basic, Bearer, or custom Authorization headers
- Define JSON-based assertions to validate status, headers, and response body
- View status, headers, and response body
- Keep a short request history
