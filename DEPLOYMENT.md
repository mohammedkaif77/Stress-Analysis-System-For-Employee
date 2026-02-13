# Employee Health Assessment - Deployment Guide

## 🚀 Deployment Ready Features

Your application is now configured for production deployment with:

- ✅ **Requirements.txt** - All Python dependencies pinned
- ✅ **Environment Variables** - Secure configuration management
- ✅ **Production Settings** - Debug mode disabled in production
- ✅ **WSGI Server** - Gunicorn for production serving
- ✅ **Procfile** - Ready for Heroku/Railway/Render
- ✅ **.gitignore** - Excludes sensitive files

## 📋 Pre-Deployment Checklist

### 1. Install Production Dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and update:
```bash
cp .env.example .env
```

**Important:** Change the `SECRET_KEY` to a random secure string:
```bash
# Generate a secure secret key
python -c "import secrets; print(secrets.token_hex(32))"
```

### 3. Test Locally with Gunicorn
```bash
gunicorn app:app
```
Access at `http://localhost:8000`

## 🌐 Deployment Platforms

### Heroku Deployment

1. **Install Heroku CLI**
   ```bash
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   ```

2. **Login and Create App**
   ```bash
   heroku login
   heroku create your-app-name
   ```

3. **Set Environment Variables**
   ```bash
   heroku config:set SECRET_KEY=your-secret-key-here
   heroku config:set FLASK_ENV=production
   ```

4. **Deploy**
   ```bash
   git init
   git add .
   git commit -m "Initial deployment"
   git push heroku main
   ```

5. **Open Your App**
   ```bash
   heroku open
   ```

### Railway Deployment

1. **Connect Repository**
   - Go to [railway.app](https://railway.app)
   - Click "New Project" → "Deploy from GitHub"
   - Select your repository

2. **Configure Environment Variables**
   - Go to Variables tab
   - Add `SECRET_KEY`, `FLASK_ENV=production`

3. **Deploy**
   - Railway auto-detects Flask and deploys automatically

### Render Deployment

1. **Create Web Service**
   - Go to [render.com](https://render.com)
   - New → Web Service
   - Connect your repository

2. **Configuration**
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
   - **Environment:** Python 3

3. **Environment Variables**
   - Add `SECRET_KEY`, `FLASK_ENV=production`

### Azure App Service Deployment

1. **Install Azure CLI**
   ```bash
   # Download from https://docs.microsoft.com/cli/azure/install-azure-cli
   ```

2. **Login and Create App**
   ```bash
   az login
   az webapp up --name your-app-name --sku B1 --runtime "PYTHON:3.10"
   ```

3. **Set Environment Variables**
   ```bash
   az webapp config appsettings set --name your-app-name --resource-group your-resource-group --settings SECRET_KEY=your-secret-key FLASK_ENV=production
   ```

### Google Cloud Run Deployment

1. **Create Dockerfile** (if needed)
2. **Build and Deploy**
   ```bash
   gcloud run deploy employee-health-assessment --source .
   ```

## 📁 Project Structure

```
final projectcc1- Copy/
├── app.py                          # Main Flask application
├── requirements.txt                # Python dependencies
├── Procfile                        # Process file for deployment
├── .env.example                    # Environment variables template
├── .gitignore                      # Git ignore rules
├── random_forest_model_no_bio.pkl  # ML model
├── templates/                      # HTML templates
│   ├── stress_predict.html
│   ├── results.html
│   └── medical_professionals.html
└── static/                         # Static files
    ├── High_Stress_Wellness_Guidelines.pdf
    ├── Medium_Stress_Wellness_Guidelines.pdf
    └── Low_Stress_Wellness_Guidelines.pdf
```

## 🔒 Security Best Practices

1. **Never commit `.env` file** - It's in `.gitignore`
2. **Use strong SECRET_KEY** - Generate with `secrets.token_hex(32)`
3. **Set FLASK_ENV=production** - Disables debug mode
4. **Use HTTPS in production** - Most platforms provide this automatically
5. **Keep dependencies updated** - Run `pip list --outdated` regularly

## 🧪 Testing Before Deployment

```bash
# Test with production settings locally
export FLASK_ENV=production
export SECRET_KEY=test-secret-key
gunicorn app:app

# Access at http://localhost:8000
```

## 📊 Application Features

- **Stress Assessment** - ML-based prediction using Random Forest
- **Personalized Results** - Tailored recommendations by stress level
- **Wellness Guides** - Downloadable PDF resources
- **Medical Professionals** - Directory of mental health providers
- **Wellness Resources** - External resource library integration

## 🛠 Troubleshooting

### Port Issues
If port 5000 is in use:
```bash
export PORT=8080
gunicorn app:app
```

### Missing Dependencies
```bash
pip install -r requirements.txt --upgrade
```

### Model File Not Found
Ensure `random_forest_model_no_bio.pkl` is in the root directory and not in `.gitignore`

### Static Files Not Loading
Check that `static/` folder contains all PDF files

## 📞 Support

For deployment issues, check:
- Platform-specific documentation
- Application logs: `heroku logs --tail` or platform equivalent
- Flask error messages in console

## 🎉 Deployment Complete!

Your Employee Health Assessment application is ready for production deployment!
