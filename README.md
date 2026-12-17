# 🏫 CampusTwin – Maintenance Management System

**A Web-Based Campus Visualization and Maintenance Management System**

CampusTwin is an interactive web-based platform designed to simplify campus navigation, building visualization, classroom inspection, and infrastructure maintenance management. It combines interactive maps, 2D building blueprints, and 3D classroom models to create a digital representation of campus infrastructure.

The platform provides role-based interfaces for students/users, administrators, and maintenance technicians, enabling better visualization and coordination of campus maintenance activities.

---

## ✨ Key Features

### 🗺️ Interactive Campus Navigation
- Interactive campus map using React Leaflet.
- Campus selection and location-based navigation.
- Visual representation of campus buildings and blocks.
- Map integration with OpenStreetMap and Esri Satellite imagery.

### 📐 2D Building Blueprint
- Interactive SVG-based building blueprints.
- Select individual classrooms directly from the blueprint.
- Navigate between campus, buildings, blocks, and classrooms.
- Structured visualization of classroom layouts.

### 🧊 3D Classroom Visualization
- Interactive 3D classroom models.
- Built using Three.js and React Three Fiber.
- GLB/glTF model support.
- Rotate, zoom, and inspect classroom structures.
- Reusable 3D models for identical classroom layouts.

### 🔧 Maintenance Management
- Maintenance issue visualization.
- Display issue details, including location, priority, description, and status.
- Administrator interface for monitoring maintenance issues.
- Technician interface for viewing assigned maintenance tasks.
- Maintenance status tracking.

### 🔐 Authentication & Role-Based Access
- Google authentication using Firebase Authentication.
- Institutional email-based access control.
- Role-specific interfaces for users, administrators, and technicians.
- Protected application routes.
- Secure sign-out functionality.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Routing | React Router |
| Mapping | React Leaflet, Leaflet |
| Map Services | OpenStreetMap, Esri Satellite |
| 3D Visualization | Three.js, React Three Fiber, React Drei |
| 3D Modeling | Blender, GLB/glTF |
| Authentication | Firebase Authentication |
| Backend | Node.js, Express.js |
| Database | Supabase PostgreSQL |
| API | Supabase REST API |
| Deployment | Vercel |
| Version Control | Git, GitHub |

---

## ⚙️ How It Works

The application follows a structured navigation workflow:

1. **Authentication:** Users sign in through the configured Google authentication system.
2. **Role Identification:** The application determines the user's access role.
3. **Campus Selection:** Users select the available campus.
4. **Block Selection:** Users navigate through the campus map and select a building block.
5. **Blueprint Visualization:** The corresponding 2D building blueprint is displayed.
6. **Classroom Selection:** Users select a classroom from the interactive blueprint.
7. **3D Inspection:** The selected classroom's 3D model is loaded for interactive inspection.
8. **Maintenance Management:** Users can access the relevant maintenance functionality according to their assigned role.

---

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| User | Campus navigation, blueprint viewing, classroom selection, and 3D inspection. |
| Administrator | View maintenance issues, monitor their status, and access technician information. |
| Technician | View assigned maintenance issues, inspect issue details, and update maintenance status. |
| System Maintainer | Maintain application code, configurations, database integration, and 3D assets. |

---

## 🚀 Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm (Node Package Manager)
- Git
- A modern web browser with WebGL support

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd campus-twin
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory and provide the required configuration values.

Example:

```env
REACT_APP_FIREBASE_API_KEY=your_firebase_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain

REACT_APP_SUPABASE_URL=your_supabase_url
REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
```

**Note:** Use the exact environment variable names referenced in the project's source code. Additional configuration may be required depending on the enabled services.

Never commit private credentials or secret keys to GitHub.

### 5. Start the Development Server

```bash
npm start
```

The application will generally be available at:

```text
http://localhost:3000
```

---

## 📁 Project Modules

The application is organized around the following major modules:

- **Authentication Module:** Handles Google sign-in, authentication state, and protected routes.
- **Campus Navigation Module:** Manages campus selection and interactive map visualization.
- **Blueprint Module:** Displays building layouts and handles classroom selection.
- **3D Visualization Module:** Loads and renders interactive classroom models.
- **Maintenance Module:** Handles maintenance issue information and role-specific interfaces.
- **Backend & Database Module:** Supports building data retrieval and maintenance-related data management.

---

## 🔒 Security

- Firebase Authentication handles user authentication.
- Protected routes restrict access to authenticated users.
- Role-based logic controls access to application interfaces.
- Environment variables are used for service configuration.
- Database access should follow the configured Supabase security policies.

---

## 📌 Project Scope

CampusTwin is developed as a prototype for campus visualization and maintenance management.

The current project focuses on configured campus and building data, interactive campus navigation, classroom visualization, and role-based maintenance interfaces.

The architecture is designed to support future expansion, including additional campuses, buildings, classrooms, 3D assets, and maintenance workflows.

---

## 📚 References & Documentation

- [React Documentation](https://react.dev/)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Three.js Documentation](https://threejs.org/docs/)
- [React Three Fiber](https://r3f.docs.pmnd.rs/)
- [React Leaflet](https://react-leaflet.js.org/)
- [Leaflet Documentation](https://leafletjs.com/reference.html)
- [Supabase Documentation](https://supabase.com/docs)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [Vercel Documentation](https://vercel.com/docs)

---

**CampusTwin – Visualizing Campus Infrastructure, Simplifying Maintenance.**
