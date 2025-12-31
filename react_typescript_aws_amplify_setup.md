# React + TypeScript + AWS Amplify Setup Guide

This guide explains how to initialize a React project using Vite and integrate it with an AWS Amplify backend using the Amplify Sandbox.

---

## Installation

### 1. Create a React + TypeScript project with Vite

```bash
npm create vite@latest .
# Select: React + TypeScript
```

### 2. Initialize AWS Amplify backend

```bash
npm create amplify@latest
```

This command bootstraps the Amplify backend configuration for your project.

---

## Initial Project Configuration

### Configure Amplify in the React application

After creating the Amplify sandbox, you must register Amplify in your React app.

Edit `src/main.tsx` and add the following imports and configuration:

```ts
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.tsx'
import { Amplify } from 'aws-amplify'
import outputs from '../amplify_outputs.json'

Amplify.configure(outputs)

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

This connects your frontend application to the Amplify backend using the generated configuration.

---

## Essential Steps for Every New Project

1. Initialize the frontend framework (Vite, Next.js, etc.)
```bash
npm create vite@latest
```

2. Add Amplify to the project
```bash
npm create amplify@latest
```

3. Create and start the Amplify sandbox
```bash
npx ampx sandbox
```

4. Register Amplify in your application
```ts
import { Amplify } from 'aws-amplify'
import outputs from '../amplify_outputs.json'
Amplify.configure(outputs)
```

---

## Available Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Starts the Vite development server |
| `npx ampx sandbox` | Starts the Amplify sandbox environment |
| `npx ampx help` | Displays the list of available Amplify CLI commands |

---

## Amplify Sandbox Configuration

When you run:

```bash
npx ampx sandbox
```

Amplify automatically provisions the backend and outputs information similar to:

```text
Amplify Sandbox

Identifier:   ecs50
Stack:        amplify-coolapp-ecs50-sandbox-2260eb92d6
Region:       us-east-1

✔ Backend synthesized in 3.66 seconds
✔ Type checks completed in 10.74 seconds
✔ Built and published assets
✔ Deployment completed in 204.475 seconds

AppSync API endpoint = 
https://bldvau6mpfcsbgjdsku3dx75vu.appsync-api.us-east-1.amazonaws.com/graphql

[Sandbox] Watching for file changes...
File written: amplify_outputs.json
```

### What the sandbox does

- Automatically generates `amplify_outputs.json`
- Creates a GraphQL API endpoint (AppSync)
- Runs in watch mode to detect file changes
- Uses the default system user identifier

---

## Project Structure

```text
/
├── src/        # React source code
├── amplify/    # AWS Amplify backend configuration
├── public/     # Static assets
├── amplify_outputs.json
└── package.json
```

---

## Notes & Best Practices

- Do not manually edit `amplify_outputs.json`
- Commit `amplify_outputs.json` only if required by your workflow
- The sandbox is ideal for local development and rapid iteration
- Use environments (dev, staging, prod) later as your project grows