# AI-Based Bike Theft Prevention and Live Tracking System

An AI-based bike security system using Face Recognition to unlock, GPS for live tracking, and remote engine lock. If an unknown person tries to start the bike, the system triggers a buzzer and sends a photo with live location alert to the owner. It also supports Geo-fencing, theft detection, and real-time map view. Built with Python, OpenCV, and IoT for smart and low-cost bike protection.

## About The Project

Bike theft is increasing day by day. This project prevents bike theft using AI and IoT. Only the owner's face can start the bike. If an unknown person tries to start it, the system sends a photo and live location alert to the owner and locks the engine remotely.

## Features

- Face Recognition Unlock
- Live GPS Tracking on Map
- Remote Engine Lock / Unlock
- Geo-Fencing Alert
- Theft Detection with Buzzer Alarm
- Photo + Location Alert to Owner
- Mobile Friendly Dashboard

## Tech Stack

- Language: Python
- Face Recognition: OpenCV, face_recognition
- Backend: Flask
- Frontend: HTML, CSS, JavaScript
- Hardware: ESP32 / Raspberry Pi, GPS Module, Buzzer, Relay
- Database: SQLite / Firebase

## How It Works

1. Owner scans face - Bike unlocks
2. Unknown person tries - Buzzer sounds and photo is sent to owner
3. Bike moves outside Geo-Fence - Alert is sent
4. Owner can lock engine remotely from app
5. Live location can be viewed on map

## How To Run

```bash
git clone https://github.com/Hemanth-0102/AI-Based-Bike-Theft-Prevention-and-Live-Tracking-System.git
pip install opencv-python flask face_recognition
python app.py
