
# Aqua Culture Management System - Architecture Diagram

This diagram outlines the technical architecture of the application, detailing the frontend, backend services, and deployment infrastructure.

```
+------------------+
|       User       |
|  (Web Browser)   |
+------------------+
        |
        v
+--------------------------------+
|    Firebase App Hosting        |
| (Serves the Next.js application) |
+--------------------------------+
        |
        v
+-------------------------------------------------------------------------+
|                           Next.js Application                           |
|-------------------------------------------------------------------------|
|                                                                         |
|  +---------------------------+       +--------------------------------+  |
|  |    Frontend (Client)      |       |      Backend (Server-Side)     |  |
|  |---------------------------|       |--------------------------------|  |
|  | - React Components        |       | - Next.js API Routes (App Router)|  |
|  | - ShadCN UI               |       | - Server Components            |  |
|  | - Recharts for Charts     |       | - Business Logic               |  |
|  | - Tailwind CSS for Styling|       |                                |  |
|  | - jsPDF for PDF Generation|       |                                |  |
|  +---------------------------+       +--------------------------------+  |
|                |                                    |                   |
|                +------------------------------------+                   |
|                                     |                                   |
|                                     v                                   |
|  +-------------------------------------------------------------------+  |
|  |                        Data & Services Layer                        |  |
|  |-------------------------------------------------------------------|  |
|  |                                                                   |  |
|  |  [ Current: Placeholder Data (`/src/lib/placeholder-data.ts`) ]   |  |
|  |                                                                   |  |
|  |  [ Future: Firebase Services ]                                    |  |
|  |  +-----------------------+      +-------------------------------+  |  |
|  |  | Firebase Authentication |      |      Firestore Database       |  |  |
|  |  | (User Login/Register) |      | (Collections: users, etc.)    |  |  |
|  |  +-----------------------+      +-------------------------------+  |  |
|  |                                                                   |  |
|  +-------------------------------------------------------------------+  |
|                                                                         |
+-------------------------------------------------------------------------+

```

### Architecture Layers Explained:

1.  **User (Client-Side):** The user interacts with the application through a web browser.
2.  **Firebase App Hosting:** The Next.js application is deployed and served from Firebase's managed hosting service, ensuring scalability and performance.
3.  **Next.js Application (Frontend):** This is the core of the user interface, built with React and Next.js.
    *   **UI Components:** Reusable components from **ShadCN UI** create a consistent and modern user experience.
    *   **Styling:** **Tailwind CSS** provides a utility-first approach to styling, allowing for a responsive and customizable design.
    *   **Data Visualization:** **Recharts** is used to render the interactive charts on the dashboard.
    *   **PDF Generation:** **jsPDF** and **html2canvas** work on the client-side to convert report content into downloadable PDF files.
4.  **Next.js Application (Backend):**
    *   **App Router & Server Components:** The Next.js App Router handles navigation, and Server Components are used to render parts of the UI on the server, improving load times.
5.  **Data & Services Layer:**
    *   **Current State:** The application currently uses static **placeholder data** located in `src/lib/placeholder-data.ts`. This allows for rapid prototyping and UI development.
    *   **Future State (Firebase):** The architecture is designed to easily integrate with Firebase for a fully dynamic backend.
        *   **Firebase Authentication** will manage user registration and login securely.
        *   **Firestore Database** will serve as the NoSQL database to store and manage all application data in real-time.

