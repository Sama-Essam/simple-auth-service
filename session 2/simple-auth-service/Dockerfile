# 1. Base image: Use node:18-alpine. Do not use ubuntu:latest or unversioned tags.
FROM node:18-alpine

# 2. Working directory: Set the working directory to /app.
WORKDIR /app

# 3. Layer caching: Copy dependency manifests FIRST. 
# (We copy package*.json to ensure we get package-lock.json too, which 'npm ci' needs)
COPY package*.json ./

# Install dependencies using 'npm ci' to ensure a clean, deterministic install.
RUN npm ci

# Copy the rest of the application code.
COPY . .

# 4. Non-root execution: The container must run as the 'node' user, not as root.
USER node

# 5. Health check: Run a script every 30 seconds to ensure the app is alive.
HEALTHCHECK --interval=30s CMD node -e "require('./src/index.js')"

# 6. Start command: Define the default command to start the app.
CMD ["node", "src/index.js"]