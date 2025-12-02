# Kubernetes Beginner Lab

This is a simple Node.js application with a web-based calculator for learning Kubernetes deployment.

## Local Development

1. Install dependencies: `npm install`
2. Run the app: `npm start`
3. Visit http://localhost:3000 for the API or http://localhost:3000/index.html for the calculator

## Docker

Build the image: `docker build -t k8s-beginner-lab .`

Run locally: `docker run -p 3000:3000 k8s-beginner-lab`

## Kubernetes

Deploy to Kubernetes using the manifests in the `k8s/` directory.