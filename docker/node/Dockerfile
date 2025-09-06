FROM node:latest

# Set working directory
WORKDIR /var/www

# Install npm dependencies
COPY ./src/package*.json ./
RUN npm install

# Expose port for Vite
EXPOSE 5173
