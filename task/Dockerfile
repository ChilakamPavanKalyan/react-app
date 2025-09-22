# ----------- Build Stage -------------
FROM node:20-alpine AS builder

# Set working directory
WORKDIR /app

# Copy dependency files (package.json and package-lock.json)
COPY package*.json ./

# Install dependencies (including production dependencies)
RUN npm install

# Copy the rest of the app's source code
COPY . .

# Build the React app for production
RUN npm run build


# ----------- Production Stage -------------
FROM node:20-alpine AS runner

# Install 'serve' globally to serve static files
RUN npm install -g serve

# Set working directory in the runner image
WORKDIR /app

# Copy build artifacts from the builder stage
COPY --from=builder /app/build ./build

# Expose port 80 (standard HTTP port)
EXPOSE 80

# Add a health check to monitor if the app is running
HEALTHCHECK --interval=30s --timeout=30s --retries=3 \
  CMD curl --fail http://localhost/ || exit 1

# Command to run the app using 'serve'
CMD ["serve", "-s", "build", "-l", "80"]
