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

## Pushing to GitHub

To push the project to GitHub:

1. Initialize Git (if not already done):
   ```
   git init
   git branch -m main
   ```

2. Add and commit files:
   ```
   git add .
   git commit -m "Initial commit: Basic Angular app in Docker"
   ```

3. Add the remote repository:
   ```
   git remote add origin https://github.com/hit3k/angular-docker-testapp
   ```

4. Push to GitHub:
   ```
   git push -u origin main
   ```

Note: Ensure you have Git configured with your credentials and the repository exists on GitHub. If using HTTPS, you may need a personal access token for authentication.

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