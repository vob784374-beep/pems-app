# =============================================================================
# React Frontend Dockerfile
# Service: child-schedule-frontend
# =============================================================================

# Build Stage
FROM node:20-alpine AS frontend-builder

# Set working directory
WORKDIR /app

# Copy package files
COPY frontend/package.json frontend/package-lock.json* ./

# Install dependencies
RUN npm ci --legacy-peer-deps

# Copy source code
COPY frontend/ ./

# Build the application
RUN npm run build

# =============================================================================
# Production Stage: Nginx
# =============================================================================
FROM nginx:alpine AS frontend-production

# Remove default nginx config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom nginx config
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf

# Copy built static files from builder stage
COPY --from=frontend-builder /app/dist /usr/share/nginx/html

# Expose port 3000 (custom port, not default 80)
EXPOSE 3000

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
