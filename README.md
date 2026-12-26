**NEXUS-DR: Landslide Early Warning & Disaster Management System**

Smart India Hackathon (SIH) 2026 Prototype
A real-time disaster management and predictive alert platform designed to detect, monitor, and issue early warnings for landslide-prone regions.

📌 Problem Statement & Overview

Landslides cause severe loss of life, infrastructure damage, and isolation in hilly and mountainous regions—often triggered by intense rainfall, soil saturation, and seismic activity. NEXUS-DR bridges the gap between environmental monitoring and rapid community response by combining real-time risk assessment with instant multi-channel alerts and evacuation routing.

✨ Key Features

• Real-Time Landslide Risk Monitoring: Tracks critical environmental parameters (rainfall intensity, soil moisture, slope stability, and weather forecasts) to calculate dynamic risk levels.
• Instant Multi-Level Alert System: Dispatches color-coded early warnings (Watch, Advisory, Critical Evacuation) to residents, local authorities, and emergency responders.
• Interactive Hazard Map: Visualizes high-risk landslide zones, active alert perimeters, safe shelters, and blocked or vulnerable roadways.
• SOS & Incident Reporting: Allows citizens on the ground to report early warning signs (such as ground cracks, mudslides, or fallen trees) with geolocation tags.
• Emergency Resource & Shelter Locator: Guides affected communities to the nearest relief camps, medical centers, and safe evacuation routes.

🛠️ Tech Stack

(Update this section to match the exact technologies used in your prototype)
• Frontend: React.js / HTML5, CSS3, JavaScript, Tailwind CSS
• Backend: Node.js / Express.js (or Python / Flask / FastAPI)
• Database: MongoDB / Firebase / PostgreSQL
• APIs & Mapping: Leaflet.js / Google Maps API, OpenWeatherMap API
• Alerting / Notifications: Twilio / Firebase Cloud Messaging (FCM)

🚀 Getting Started


Prerequisites

Make sure you have the following installed on your machine:
• Node.js (v16 or higher)
• Git

Installation & Local Setup

1. Clone the repository:bash
git clone https://github.com/V-S-AISHWARYA/NEXUS-DR-Disaster-Management---SIH.git
cd NEXUS-DR-Disaster-Management---SIH
Use code with caution.
2. Install dependencies:bash
npm install
Use code with caution.
3. Configure environment variables:
Create a .env file in the root directory and add your API keys:env
PORT=5000
WEATHER_API_KEY=your_api_key_here
MAPS_API_KEY=your_maps_key_here
Use code with caution.
4. Run the application:bash
npm start
Use code with caution.
Open http://localhost:3000 in your browser to view the prototype.

📂 Project Structure

Show Code
Download diagram SVG

🔮 Future Scope

• IoT Sensor Integration: Direct ingestion from on-ground piezometers, inclinometers, and rain gauges.
• ML-Based Predictive Modeling: Training historical rainfall and geological datasets to forecast landslide probability 24–48 hours in advance.
• Offline SMS / Mesh Alerts: Delivering critical evacuation alerts in low-connectivity or network-blackout zones.

👩‍💻 Author & Team

• V. S. Aishwarya – GitHub Profile
• Developed for Smart India Hackathon (SIH)
