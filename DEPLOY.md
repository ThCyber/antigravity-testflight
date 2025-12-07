# Deployment Guide

This guide explains how to deploy the Research Visualization app to a Linux server.

## Option 1: Docker (Recommended)

This method is the easiest as it handles all dependencies and server configuration for you.

### Prerequisites
- Docker installed on your server.

### 1. Build the Image
You need to provide your Gemini API key during the build process.

```bash
# Replace 'your_actual_api_key_here' with your real key
docker build --build-arg GEMINI_API_KEY=your_actual_api_key_here -t research-viz .
```

### 2. Run the Container
Run the container mapping port 80 of the container to a port on your server (e.g., 8080).

```bash
docker run -d -p 8080:80 --name research-viz-app research-viz
```

Your app will now be accessible at `http://your-server-ip:8080`.

---

## Option 2: Manual Deployment (Nginx)

If you prefer not to use Docker, you can build the app and serve it with Nginx directly.

### 1. Build the App
Run this on your local machine or the server (requires Node.js).

```bash
# Ensure GEMINI_API_KEY is set in your environment or .env.local
export GEMINI_API_KEY=your_api_key
npm install
npm run build
```

This will create a `dist` folder.

### 2. Configure Nginx
Install Nginx on your server (`sudo apt install nginx`).

Copy the `dist` folder to your server, for example to `/var/www/research-viz`.

Create a new Nginx site configuration (or modify `/etc/nginx/sites-available/default`):

```nginx
server {
    listen 80;
    server_name your-domain.com; # or your server IP

    root /var/www/research-viz;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Restart Nginx:
```bash
sudo systemctl restart nginx
```

---

## Option 3: Vercel (Cloud)

This is the easiest way to deploy to the cloud.

### 1. Install Vercel CLI (Optional)
If you want to deploy from your terminal:
```bash
npm install -g vercel
```

### 2. Deploy
Run the deploy command:
```bash
vercel
```
Follow the prompts. It will automatically detect the Vite settings.

### 3. Configure Environment Variables
**Important:** You must set your `GEMINI_API_KEY` in the Vercel dashboard.
1.  Go to your project on Vercel.
2.  Navigate to **Settings** > **Environment Variables**.
3.  Add `GEMINI_API_KEY` with your key value.
4.  Redeploy if necessary.
