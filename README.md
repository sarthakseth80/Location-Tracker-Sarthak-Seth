# 🌍 Live Location Tracker

A real-time GPS location tracking tool built with Node.js, Socket.IO, and Cloudflare Tunnel. It silently captures live GPS coordinates from a target device and streams them to an admin dashboard on a live map — useful for seminars, educational environments, and ethical hacking demonstrations.

# --- Made by Sarthak Seth ---


---

## 🛠️ Tech Stack

| Layer      | Technology            |
|------------|-----------------------|
| Backend    | Node.js, Express      |
| Real-time  | Socket.IO             |
| Tunneling  | Cloudflared           |
| Templating | Tarkine               |
| Frontend   | HTML, CSS, JavaScript |

---

## 📁 Project Structure

```
live-location-tracker/
├── public/
│   └── weather.png          # Static assets
├── views/
│   ├── login.html           # Admin login page
│   ├── home.html            # Admin dashboard (target list)
│   ├── map.html             # Live map view per target
│   └── weather.html         # Phishing page shown to target
├── config.js                # Port, credentials, token
├── router.js                # All Express routes
├── server.js                # Entry point, tunnel setup
└── package.json
```

---

## ⚙️ Prerequisites

- **Node.js** v16 or higher
- **npm**

---

## 🚀 Installation & Usage

### 1. Clone the repository
```bash
git clone 
cd live-location-tracker
```

### 2. Install dependencies
```bash
npm install
```

### 3. Run the application
```bash
npm start
```

On startup, two URLs will be printed in the terminal:
```
LOCAL  : http://localhost:6589
REMOTE : https://xyz.trycloudflare.com   ← share this with the target
```

### 4. Login to admin dashboard
Open `http://localhost:6589` in your browser.

```
Username: admin
Password: admin
```

---

## 🔄 How It Works

1. **Server starts** → Cloudflare tunnel generates a public HTTPS URL automatically
2. **Share the URL** → Target opens it and sees a fake "Weather App"
3. **Target clicks "Check Weather"** → Browser prompts for location permission
4. **If allowed** → GPS coordinates are silently POSTed to the server every 5 seconds
5. **Admin dashboard** → Shows all connected targets; click any to view live map

---

## 🗺️ Routes

| Method | Route | Description |
|---|---|---|
| GET | `/login` | Admin login page |
| POST | `/login` | Authenticate admin |
| GET | `/weather` | Phishing page (sent to target) |
| POST | `/weather` | Receives GPS coords from target |
| GET | `/` | Admin dashboard (lists targets) |
| GET | `/map?id=xxx` | Live map for a specific target |

---

## 💻 Development Mode

For auto-restart on file changes, use:

```bash
npm run dev
```

> Requires nodemon: `npm install -g nodemon`

Watches all `.html` and `.js` files and restarts the server automatically on save.

---

## ⚠️ Disclaimer

This tool is intended **strictly for educational purposes** — seminars, labs, and ethical hacking demonstrations in controlled environments.

**Using this tool on real individuals without their explicit consent is illegal** and punishable under cybercrime laws. The author and contributors are not responsible for any misuse.

---

## 📄 License
##                           Made By Sarthak Seth
ISC