# CareBridge AI - Deployment Guide

## Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- Git
- Railway account (free at https://railway.app)

## Quick Deployment to Railway (Recommended)

Railway is the easiest option as it can host both frontend and backend together in a single deployment.

### Step 1: Push to GitHub

1. Initialize git repository (if not already done):
```bash
cd CareBridge-AI
git init
git add .
git commit -m "Initial commit"
```

2. Create a new repository on GitHub
3. Push your code:
```bash
git remote add origin https://github.com/YOUR_USERNAME/carebridge-ai.git
git branch -M main
git push -u origin main
```

### Step 2: Deploy to Railway

1. Go to [Railway](https://railway.app)
2. Sign up or log in
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your `carebridge-ai` repository
5. Railway will automatically detect the configuration and deploy

### Step 3: Configure Environment Variables

1. In your Railway project, go to "Variables" tab
2. Add the following environment variables:
   - `GROQ_API_KEY`: Your Groq API key
   - `PORT`: 5000 (default)
   - `NODE_ENV`: production

### Step 4: Access Your Deployed App

1. Railway will provide a public URL (e.g., `https://carebridge-ai.up.railway.app`)
2. Click on the URL to access your deployed application
3. The app will be live and accessible from anywhere!

## Alternative Deployment Options

### 1. Backend Configuration

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file:
```bash
cp .env.example .env
```

4. Edit `.env` file and add your API keys:
```env
PORT=5000
NODE_ENV=production
GROQ_API_KEY=your_actual_groq_api_key_here
```

### 2. Frontend Build

1. Navigate to the root directory:
```bash
cd CareBridge-AI
```

2. Install dependencies:
```bash
npm install
```

3. Build for production:
```bash
npm run build
```

The build output will be in the `dist/` directory.

## Deployment Options

### Option 1: Local Production Deployment

#### Start Backend:
```bash
cd backend
npm start
```

The backend will run on `http://localhost:5000`

#### Serve Frontend:
You can use any static file server to serve the `dist/` directory:

Using `serve` (recommended):
```bash
npm install -g serve
cd dist
serve -s . -p 3000
```

Using Python:
```bash
cd dist
python -m http.server 3000
```

Using Node.js http-server:
```bash
npm install -g http-server
cd dist
http-server -p 3000
```

The frontend will be available at `http://localhost:3000`

### Option 2: Cloud Deployment (Vercel + Render/Railway)

#### Frontend (Vercel):

1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your repository
4. Configure build settings:
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`
5. Add environment variables if needed
6. Deploy

#### Backend (Render/Railway):

1. Go to [Render](https://render.com) or [Railway](https://railway.app)
2. Create a new Web Service
3. Connect your GitHub repository
4. Configure:
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Environment Variables**: Add your GROQ_API_KEY and other env vars
5. Deploy

### Option 3: Single Server Deployment

If deploying both frontend and backend on the same server:

1. Build the frontend:
```bash
npm run build
```

2. Serve frontend from backend:
   - Move the `dist/` folder to the backend directory
   - Update `backend/server.js` to serve static files:

```javascript
import express from "express";
import path from "path";
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

const app = express();

// Serve static files from dist
app.use(express.static(path.join(__dirname, 'dist')));

// API routes
app.use("/api", apiRoutes);

// Serve index.html for all other routes (SPA support)
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'dist', 'index.html'));
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

3. Start the server:
```bash
cd backend
npm start
```

## Important Notes

### API Configuration
- The frontend is configured to proxy API requests to `http://localhost:5000` in development
- In production, you may need to update the API base URL in your frontend code or use relative paths
- If deploying to different domains, update the API calls to use the production backend URL

### Database
- Currently uses a local JSON file database (`backend/data/database.json`)
- For production, consider migrating to a proper database (PostgreSQL, MongoDB, etc.)
- Ensure the `data/` directory has proper write permissions

### File Uploads
- Uploaded documents are stored in `backend/uploads/documents/`
- Ensure this directory exists and has proper write permissions
- For production, consider using cloud storage (AWS S3, Cloudinary, etc.)

### Security
- Never commit `.env` files to version control
- Use strong API keys and rotate them regularly
- Implement rate limiting for API endpoints
- Add authentication/authorization for sensitive endpoints
- Enable HTTPS in production

### OCR Dependencies
- Tesseract.js works in the browser for image OCR
- PDF OCR requires Poppler to be installed on the server
- Install Poppler: https://github.com/oschwartz10612/poppler-windows/releases/ (Windows)
- Set `POPPLER_PATH` environment variable if needed

## Testing the Deployment

1. Check if backend is running:
```bash
curl http://localhost:5000/
```

2. Check if frontend is accessible:
   - Open browser and navigate to your frontend URL
   - Test user registration/login
   - Test document upload
   - Test health profile features

3. Monitor logs for errors:
```bash
# Backend logs
cd backend
npm start

# Frontend logs (if using serve)
cd dist
serve -s . -p 3000
```

## Troubleshooting

### Backend won't start:
- Check if port 5000 is already in use
- Verify all dependencies are installed
- Check environment variables are set correctly
- Review error logs

### Frontend build fails:
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version (should be v18+)
- Review build error logs

### API calls failing:
- Check CORS configuration in backend
- Verify API base URLs are correct
- Check network tab in browser for specific errors
- Ensure backend is running and accessible

### File uploads failing:
- Check upload directory permissions
- Verify file size limits in multer configuration
- Check available disk space

## Performance Optimization

- Enable gzip compression on the server
- Implement caching headers for static assets
- Consider CDN for static files
- Optimize images before upload
- Implement lazy loading for large datasets

## Monitoring

- Set up error tracking (Sentry, LogRocket)
- Monitor API response times
- Track user analytics
- Set up uptime monitoring
- Implement health check endpoints
