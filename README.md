# 🎯 MiraCount — Real-time People Detection & Analytics System

> **商用展開済み** | Deployed to **~50 locations in Japan** | **~200 cameras** operating daily

[![Python](https://img.shields.io/badge/Python-3.8-blue?logo=python)](https://python.org)
[![YOLOv5](https://img.shields.io/badge/AI-YOLOv5-red)](https://github.com/ultralytics/yolov5)
[![CakePHP](https://img.shields.io/badge/Backend-CakePHP-crimson?logo=php)](https://cakephp.org)
[![MySQL](https://img.shields.io/badge/DB-MySQL%20%2F%20Redis-orange?logo=mysql)](https://mysql.com)
[![License](https://img.shields.io/badge/License-Commercial-gold)](./LICENSE)

---

## 📌 Overview

**MiraCount** is a production-grade AI surveillance and analytics system that detects and tracks people in real-time from IP camera feeds. Developed at VTM Co., Ltd. and commercially deployed to **Avix Inc. (Japan)** for digital signage projects.

```
IP Camera / Video File
        ↓
  [Python Detection Engine]
  YOLOv5 + StrongSORT
        ↓
  In/Out Count + Zone Management
        ↓
  [Backend API – CakePHP]
        ↓
  Dashboard / Reports / CSV Export
```

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| 🔍 Real-time Detection | YOLOv5-based person detection from IP camera streams |
| 🏃 Tracking | StrongSORT multi-object tracking with persistent IDs |
| 📊 Zone Management | Configurable zones via JSON, supports 4 cameras per location |
| 📈 Analytics Dashboard | ECharts-powered reports with daily/weekly/monthly views |
| 📤 Data Export | CSV export, REST API for third-party integration |
| 🔔 Monitoring | Auto-restart on failure + SNS/email alert to ops team |
| 💾 Standalone App | PyInstaller packaging — runs on Windows/Ubuntu without setup |

---

## 📐 System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   MiraCount Client                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ Camera 1 │  │ Camera 2 │  │  Camera 3 / 4    │  │
│  └────┬─────┘  └────┬─────┘  └────────┬─────────┘  │
│       └──────────────┴─────────────────┘            │
│                      ↓                              │
│          ┌───────────────────────┐                  │
│          │  Detection Engine     │                  │
│          │  YOLOv5 + StrongSORT  │                  │
│          │  Zone Config (JSON)   │                  │
│          └──────────┬────────────┘                  │
│                     ↓ Socket.IO                     │
└─────────────────────────────────────────────────────┘
                      ↓ REST API
┌─────────────────────────────────────────────────────┐
│                  MiraCount Server                     │
│  CakePHP + JWT Auth + MySQL + Redis + Socket.IO     │
│                      ↓                              │
│         ┌────────────────────────┐                  │
│         │   Web Dashboard        │                  │
│         │   jQuery + Bootstrap   │                  │
│         │   ECharts + DataTables │                  │
│         │   Fabric.js (zone UI)  │                  │
│         └────────────────────────┘                  │
└─────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

**Detection Engine (Python)**
- `Python 3.8` — core runtime
- `YOLOv5` — object detection model
- `StrongSORT` — multi-object tracking
- `PyInstaller` — standalone executable packaging
- `Socket.IO` — real-time data push to server
- `Fabric.js` — zone drawing and management UI

**Backend (PHP)**
- `CakePHP 4.x` — MVC framework
- `JWT Auth` — stateless authentication
- `MySQL` — primary database
- `Redis` — caching + real-time queue

**Frontend**
- `jQuery` + `Bootstrap` — UI framework
- `ECharts` — analytics charts
- `DataTables` — paginated data tables
- `Fabric.js` — canvas-based zone editor

**Infrastructure**
- `Ubuntu / Windows` — deployment targets
- `Amazon EC2` — cloud server (Apache/Nginx)
- Monitoring: auto-restart + SNS + email alerts

---

## 📊 Deployment Stats

```
Locations deployed:   ~50 sites across Japan
Cameras per site:      4 cameras
Total cameras:        ~200 cameras operating simultaneously
Operating hours:       10:00 – 22:00 daily (12 hours/day)
Commercial client:     Avix Inc. (Japan) — digital signage projects
License model:         Commercial license (ongoing)
Uptime:               99%+ via auto-restart monitoring
```

---

## 🔒 Privacy & Security

- All tracking data processed locally on-premise
- No video footage stored on cloud servers
- JWT-based API authentication
- Role-based access control on dashboard

---

## 👤 My Role

- **Full ownership**: requirements → design → development → testing → deployment → operations
- Designed the complete detection-to-dashboard pipeline
- Implemented zone management with Fabric.js canvas editor
- Set up monitoring system with auto-restart and alert notifications
- Coordinated with Japanese client (Avix) for requirements and reviews (Japanese/English)

---

## 📁 Repository Structure

```
MiraCount/
├── detection/              # Python detection engine
│   ├── main.py             # Entry point
│   ├── detector.py         # YOLOv5 inference
│   ├── tracker.py          # StrongSORT integration
│   ├── zone_manager.py     # Zone config & counting logic
│   └── config/
│       └── zones.json      # Zone configuration
├── backend/                # CakePHP API server
│   ├── src/Controller/
│   ├── src/Model/
│   └── config/
├── frontend/               # Dashboard UI
│   ├── templates/
│   └── webroot/
│       ├── js/
│       └── css/
└── docs/
    ├── architecture.drawio  # System diagram
    ├── api_spec.md          # API documentation
    └── deployment.md        # Setup guide
```

---

## 📄 License

This is a **commercial product**. Source code is proprietary.  
This repository serves as a **portfolio reference** — architecture, design decisions, and implementation approach are documented for professional reference.

---

*Developed by [Nguyen Van Vui](mailto:vnv1004@gmail.com) — Fullstack Engineer | AI Systems | Japan*
