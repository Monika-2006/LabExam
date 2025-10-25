# ---------- Stage 1: Build the React app ----------
FROM node:18-alpine AS build

WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy all project files
COPY . .

# Build the project (Vite will create a 'dist' folder)
RUN npm run build


# ---------- Stage 2: Serve using NGINX ----------
FROM nginx:stable-alpine

# Remove the default nginx web files
RUN rm -rf /usr/share/nginx/html/*

# Copy built files from previous stage to nginx web directory
COPY --from=build /app/dist /usr/share/nginx/html

# Copy custom nginx config (optional)
# COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80
EXPOSE 80

# Run nginx
CMD ["nginx", "-g", "daemon off;"]
