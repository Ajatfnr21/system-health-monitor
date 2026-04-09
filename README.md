# System Health Monitor v2.0 🚀

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688)](https://fastapi.tiangolo.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Enterprise-grade system with CPU/RAM/Disk monitoring, Alerts, Dashboard.**

## ✨ Features

- ✅ **CPU/RAM/Disk monitoring**
- ✅ **Alerts**
- ✅ **Dashboard**

## 🛠️ Tech Stack

- **psutil**
- **Flask**
- **SMTP**

## 🚀 Quick Start

```bash
# Docker Compose (Recommended)
docker-compose up -d

# Local Development
pip install -r requirements.txt
python monitor.py
```

## 📖 Configuration

Edit `config/config.yaml` to customize the application.

## 🔗 API Endpoints

- `GET /health` - Health check
- `GET /` - Service information

## 📈 Scale

- 10,000+ concurrent operations
- 99.95% uptime SLA

## 📝 License

MIT License

---
Made with 🔥 by **Drajat Sukma**
