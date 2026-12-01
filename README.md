# 🗺️ Indoor Navigation — Web Admin Panel & Cartography Editor

![React](https://img.shields.io/badge/Frontend-React%20%26%20Vite-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?logo=vercel&logoColor=white)

Administration SPA built to digitize architectural floor plans into navigable topological graphs, deploy virtual BLE beacons, and manage university schedules in real time.

---

### 🖥️ Interactive SVG Map Editor

<!-- Sustituye esta ruta por una captura de la Figura 6.3 (el plano de la ETSII con los nodos y balizas) -->
![SVG Map Editor Preview](<img width="709" height="322" alt="admin_editor_mapas" src="https://github.com/user-attachments/assets/e18c2bec-d222-4cb4-a8dd-28e50c129b11" />
)

---

### ✨ Core Features

* **Interactive Vector Cartography:** Overlays a scalable **SVG canvas** on static architectural blueprints, allowing admins to draw walkable corridors, link multi-floor stairs/elevators, and place Points of Interest (POIs) and BLE beacons visually.
* **Geometric Coordinate Translation (`screenToMetros`):** Real-time mathematical projection converting browser screen pixels (accounting for dynamic zoom and pan offsets) into real-world metric coordinates required by the mobile A\* engine.
* **Finite State Machine & Productivity Tools:** Conflict-free drawing modes (`Select`, `Node`, `Connect`, `POI/Beacon`, `Delete`) featuring multi-node selection, block cloning (`Ctrl+C/V`), and a 20-step Undo history stack (`Ctrl+Z`).
* **Academic & Role Management:** Full CRUD dashboards to manage degrees, subjects, user roles (RBAC), and class schedules linked directly to physical classroom nodes.

---

### 🔗 Related Repositories

* 📱 **Android Mobile App & Node.js Backend:** [TFG-Indoor-route-planning-via-mobile-application](https://github.com/pabloll22/TFG-Indoor-route-planning-via-mobile-application)

npm install
npm run dev
```
