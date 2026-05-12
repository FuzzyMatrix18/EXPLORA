EXPLORA: Unveil the World
EXPLORA is a high-performance, gamified GPS exploration web app that transforms the real world into a "Fog of War" discovery game. As you physically move through your environment, the digital fog clears, revealing a stunning 3D map and tracking your progress as you "conquer" your city.

Features
Dynamic Fog of War: A real-time interactive map overlay that clears only where you have traveled.

3D Discovery Dashboard: Advanced glassmorphism UI featuring depth-mapped cards, real-time exploration percentages, and discovery metrics.

Gamified Quests: Region-specific challenges (e.g., "The Bronx Quest") with 3D avatar progression and achievement badges.

Immersive Visuals: A "catchy" frontend utilizing mesh gradients, magnetic micro-interactions, and 3D terrain rendering.

Advanced Overlay Scrolls: Seamless UI transitions where discovery stats and leaderboards stack and blur dynamically during navigation.

Tech Stack
Frontend (The HUD)
Map Engine: Mapbox GL JS for custom vector tiles and 3D terrain.

Framework: React with Tailwind CSS for layout.

Motion: Framer Motion for physics-based UI and GSAP for advanced scroll orchestrations.

Graphics: Three.js for background interactives and 3D mesh effects.

Backend (The Spatial Brain)
Server: Node.js (TypeScript) with FastAPI for high-speed geospatial processing.

Database: PostgreSQL + PostGIS for complex "Revealed Polygon" math and spatial unions.

Real-time: Socket.io for instant "Fog Clear" events and Redis for sub-millisecond leaderboard updates.

Infrastructure: Deployed on AWS/GCP utilizing S3 for asset storage and Cloudflare for global CDN delivery.

📐 Architecture & Logic
The "Reveal" Algorithm
Ingest: The frontend streams GPS lat/long coordinates via WebSockets.

Buffer: The backend uses the PostGIS ST_Buffer function to create a circular "visibility" area around the user's location.

Union: This new area is merged into the user’s master "Explored_Area" geometry using ST_Union.

Calculate: Discovery percentages are derived by comparing the explored geometry area against total region boundaries.
