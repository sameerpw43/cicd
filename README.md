# AWS Deployment Test App

A simple Node.js Express application for testing AWS deployments.

## Local Development

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

The server will run on port 3000 (or the PORT environment variable).

## Endpoints

- `GET /` - Main endpoint with server info
- `GET /health` - Health check endpoint
- `GET /api/test` - Test API endpoint

## AWS Deployment Options

This app is ready for deployment on:
- AWS Elastic Beanstalk
- AWS Lambda (with serverless framework)
- AWS ECS
- AWS EC2

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (development/production)