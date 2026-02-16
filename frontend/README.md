# Ask Your Data (AYD) – Frontend (React)

Ask Your Data (AYD) is a chat-based BI frontend that allows users to query connected data sources using natural language and view results as interactive charts and tables.

---

## 🧰 Required Software

Make sure you have the following installed:

- **Node.js** v18 or above
- **npm** v9 or above (comes with Node.js)
- **Git** (latest stable)
- (Optional) **VS Code** or any code editor

Check versions:

```bash
node -v
npm -v
git --version
```

---

## 🚀 Tech Stack

- React + Vite
- Tailwind CSS
- ECharts
- Axios

---

## 📦 Setup

Install dependencies:

```bash
npm install
```

---

## ▶️ Run (Development)

```bash
npm run dev
```

Open in browser:

```
http://localhost:5173
```

---

## 🏗️ Build (Production)

```bash
npm run build
```

Preview production build locally:

```bash
npm run preview
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root of the frontend folder:

```env
VITE_API_PROTOCOL="http://"
VITE_API_HOST="[IP_ADDRESS]"
VITE_API_PORT="5000"

VITE_CHATBOT_API_PROTOCOL="http://"
VITE_CHATBOT_API_HOST="[IP_ADDRESS]"
VITE_CHATBOT_API_PORT_CHATBOT="6002"
```

Example:

```env
VITE_API_PROTOCOL="http://"
VITE_API_HOST="10.13.0.10"
VITE_API_PORT="5000"

VITE_CHATBOT_API_PROTOCOL="http://"
VITE_CHATBOT_API_HOST="10.13.0.10"
VITE_CHATBOT_API_PORT_CHATBOT="6002"
```

---

## ✨ Key Features

- Chat-based data exploration
- Automatic chart and table rendering
- Session-based chat history
- Favorite, like, and dislike actions
- Dashboard and report views
- Responsive UI for desktop and tablet

---

## 🔗 Backend & Service Dependencies

This frontend requires the following services to be running:

- **AYD Backend API**
  - URL: `VITE_API_PROTOCOL + VITE_API_HOST + ":" + VITE_API_PORT`

- **Chatbot / LLM Service**
  - URL: `VITE_CHATBOT_API_PROTOCOL + VITE_CHATBOT_API_HOST + ":" + VITE_CHATBOT_API_PORT_CHATBOT`

Make sure both services are reachable before starting the frontend.

---

## 🛠️ Common Issues & Fixes

- **CORS Error**
  Ensure the backend allows requests from the frontend origin (e.g., `http://<frontend-ip>:5173`).

- **API not reachable / timeout**
  Check server IP, ports (5000, 6002), firewall rules, and whether services are running.

- **Blank screen after build**
  Verify the `base` setting in `vite.config.ts` if the app is served from a subpath.

- **404 on refresh (production server)**
  Configure your web server (Nginx) to redirect all routes to `index.html`.

---

## 📁 Project Structure (High Level)

```
src/
  components/     # Reusable UI components
  pages/          # Chat, Dashboard, Settings
  services/       # API calls
  store/          # State management
  assets/         # Images & static files
```

---

## 📌 Notes

- Do not commit `.env` files to Git.
- For production, use HTTPS and proper domain configuration.
- Update environment variables based on your deployment setup.

---
