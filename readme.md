# Get My Current Coordinates

A single-page web app that shows your current **latitude**, **longitude**, and **accuracy radius** using the browser’s Geolocation API.

---

## ✨ Features

* **One-click location**: Click the button and allow the browser permission to instantly view your coordinates.
* **Copy to clipboard**: Quickly copy the current latitude & longitude.
* **Open in Google Maps**: Direct link to view your position on Google Maps.
* **Continuous tracking**: Optional “Start watching” mode updates coordinates as you move.
* **Clean, responsive UI** built with vanilla HTML, CSS, and JavaScript.

---

## 🚀 Getting Started

### 1. Clone or Download

Save the file `geolocation-current-coords.html` to a local folder.

### 2. Serve Over HTTPS or Localhost

Browsers require a secure context for geolocation. Use one of these methods:

* **Localhost** (recommended for quick testing):

  ```bash
  python -m http.server 8000
  ```

  Then visit `http://localhost:8000/geolocation-current-coords.html`.

* **Any Static Server**: Deploy to GitHub Pages, Netlify, Vercel, etc. (all provide HTTPS by default).

### 3. Allow Location Access

When prompted, click **Allow** in your browser to grant the site permission to read your location.

---

## 🛠️ How It Works

* Uses `navigator.geolocation.getCurrentPosition()` to request a single location fix.
* Uses `navigator.geolocation.watchPosition()` for continuous tracking.
* Displays coordinates and raw `Position` object in a formatted JSON block.
* Generates a Google Maps link with the captured coordinates.

---

## 📂 File Structure

```
project/
├── geolocation-current-coords.html   # Main HTML, CSS, and JS in one file
└── README.md                         # This documentation
```

---

## 🔒 Privacy & Security

* No location data is sent to any server.
* All calculations and display happen entirely in the browser.
* Your coordinates remain private unless you copy/share them.

---

## 💡 Customization

* Modify styles in the `<style>` block for your own theme.
* Integrate a reverse-geocoding API (e.g., OpenCage, Google Geocoding) to show a human-readable address.
* Hook into a backend database if you need to store or process locations.

---

## 📝 License

This project is released under the **MIT License**. Feel free to use and modify it for personal or commercial projects.
