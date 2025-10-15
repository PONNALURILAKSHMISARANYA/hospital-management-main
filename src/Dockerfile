# Stage 1: Build the app
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Serve using a lightweight web server
FROM nginx:alpine

# Copy build output from Vite to Nginx html directory
COPY --from=build /app/dist /usr/share/nginx/html

# Expose the default Nginx port
EXPOSE 5173

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
