# SecureVaultX Web - Hosting Guide

This guide covers how to deploy SecureVaultX as a web application so everyone can use it online.

## Quick Start (Local Testing)

```bash
# 1. Install dependencies
pip install -r requirements-web.txt

# 2. Run the web app
python -m securevault.web.run
```

The app will be available at `http://localhost:5000`

---

## Hosting Options

### Option 1: Railway (Recommended - Free Tier)

1. **Create an account** at [railway.app](https://railway.app)

2. **Create `railway.json`** in project root:
```json
{
    "$schema": "https://railway.app/railway.schema.json",
    "build": {
        "builder": "NIXPACKS"
    },
    "deploy": {
        "startCommand": "python -m securevault.web.run",
        "restartPolicyType": "ON_FAILURE"
    }
}
```

3. **Deploy:**
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

---

### Option 2: Render (Free Tier)

1. **Create an account** at [render.com](https://render.com)

2. **Create `render.yaml`**:
```yaml
services:
  - type: web
    name: securevaultx
    runtime: python
    buildCommand: pip install -r requirements-web.txt
    startCommand: gunicorn "securevault.web:create_app()" --bind 0.0.0.0:$PORT
    envVars:
      - key: PYTHON_VERSION
        value: 3.11
```

3. **Connect GitHub** and deploy

---

### Option 3: Heroku

1. **Create `Procfile`**:
```
web: gunicorn "securevault.web:create_app()" --bind 0.0.0.0:$PORT
```

2. **Create `runtime.txt`**:
```
python-3.11.0
```

3. **Deploy:**
```bash
heroku create securevaultx
git push heroku main
```

---

### Option 4: DigitalOcean App Platform

1. Go to [cloud.digitalocean.com/apps](https://cloud.digitalocean.com/apps)
2. Connect your GitHub repository
3. Set build command: `pip install -r requirements-web.txt`
4. Set run command: `gunicorn "securevault.web:create_app()" --bind 0.0.0.0:$PORT`

---

### Option 5: VPS (Ubuntu/Debian)

```bash
# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Install Python
sudo apt install python3.11 python3.11-venv python3-pip nginx certbot -y

# 3. Clone your project
git clone https://github.com/YOUR_USERNAME/SecureVaultX.git
cd SecureVaultX

# 4. Create virtual environment
python3.11 -m venv venv
source venv/bin/activate

# 5. Install dependencies
pip install -r requirements-web.txt

# 6. Run with Gunicorn
gunicorn "securevault.web:create_app()" --bind 0.0.0.0:5000
```

#### Nginx Configuration
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Systemd Service
Create `/etc/systemd/system/securevaultx.service`:
```ini
[Unit]
Description=SecureVaultX Web App
After=network.target

[Service]
User=www-data
WorkingDirectory=/path/to/SecureVaultX
ExecStart=/path/to/SecureVaultX/venv/bin/gunicorn "securevault.web:create_app()" --bind 127.0.0.1:5000 --workers 4
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable securevaultx
sudo systemctl start securevaultx
```

---

## Production Checklist

### Security
- [ ] Enable HTTPS (SSL/TLS)
- [ ] Set `SESSION_COOKIE_SECURE = True` in app.py
- [ ] Use a proper secret key (from environment variable)
- [ ] Set up rate limiting
- [ ] Configure CORS if needed

### Environment Variables
Set these in your hosting platform:
```
SECUREVAULT_SECRET_KEY=your-random-secret-key
SECUREVAULT_DEBUG=false
```

### Update app.py for production:
```python
app.secret_key = os.environ.get('SECUREVAULT_SECRET_KEY', secrets.token_hex(32))
app.config['SESSION_COOKIE_SECURE'] = True  # Require HTTPS
```

---

## Docker Deployment

### Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements-web.txt .
RUN pip install --no-cache-dir -r requirements-web.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "securevault.web:create_app()", "--bind", "0.0.0.0:5000", "--workers", "4"]
```

### docker-compose.yml
```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - SECUREVAULT_SECRET_KEY=${SECRET_KEY}
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

### Build and run:
```bash
docker-compose up -d
```

---

## Free Hosting Recommendations

| Platform | Free Tier | Best For |
|----------|-----------|----------|
| **Railway** | $5 credit/month | Easy deployment |
| **Render** | 750 hours/month | GitHub integration |
| **Fly.io** | 3 shared VMs | Global edge deployment |
| **Vercel** | Hobby tier | If converted to serverless |
| **PythonAnywhere** | Basic free | Python-specific hosting |

---

## Troubleshooting

### "Module not found" errors
```bash
pip install -r requirements-web.txt
```

### Port already in use
```bash
# Find and kill process on port 5000
kill $(lsof -t -i:5000)
```

### Database errors
Ensure the data directory is writable:
```bash
mkdir -p data
chmod 755 data
```

---

## Support

For issues, open a GitHub issue or check the README for contact information.
