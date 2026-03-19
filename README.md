# Testapp

A basic Angular application that displays "Hello from Angular".

## Running in Docker

To run the app in a Docker container:

1. Build the Docker image:
   ```
   docker build -t testapp .
   ```

2. Run the container:
   ```
   docker run -p 80:80 testapp
   ```

3. Open your browser and navigate to `http://localhost` to see the app.

## Local Development

If you prefer to run locally without Docker:

1. Install dependencies:
   ```
   npm install
   ```

2. Start the development server:
   ```
   npm start
   ```

3. Open your browser and navigate to `http://localhost:4200`.