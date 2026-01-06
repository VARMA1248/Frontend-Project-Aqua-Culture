# System Design

The Aqua Culture Management System is architected as a modern, single-page web application designed for performance, scalability, and maintainability. The system design prioritizes a clean separation of concerns, a robust technological foundation, and a user-centric interface that is both intuitive and responsive.

## 1. System Architecture

The application employs a **client-server architecture** built upon the **Next.js framework**. This architecture is logically divided into three primary layers: the Frontend (Client-Side), the Backend (Server-Side), and the Data & Services Layer. This layered approach ensures that the application is modular and easy to manage.

![Architecture Diagram](ARCHITECTURE.md)

### 1.1. Frontend (Client-Side)

The frontend is the layer that users interact with directly in their web browser. It is responsible for rendering the user interface, capturing user input, and providing an interactive and responsive experience.

*   **Framework and Library:** The core of the frontend is built with **React** and the **Next.js** framework, which enables powerful features like server-side rendering and static site generation.
*   **UI Components:** The user interface is constructed using **ShadCN UI**, a collection of beautifully designed, accessible, and reusable components. This ensures a consistent and modern look and feel across the entire application.
*   **Styling:** **Tailwind CSS** is used for its utility-first styling methodology. This approach allows for rapid development of responsive and customizable designs directly within the component markup.
*   **Client-Side Operations:** To enhance performance and reduce server load, certain operations are handled directly in the browser.
    *   **Data Visualization:** The interactive charts on the dashboard are rendered using **Recharts**.
    *   **PDF Generation:** Financial reports and salary slips are generated on the client-side using a combination of **jsPDF** and **html2canvas**, allowing users to create documents even with intermittent internet connectivity.

### 1.2. Backend (Server-Side)

The backend logic is seamlessly integrated within the Next.js framework, leveraging its server-side capabilities to handle routing, data fetching, and rendering.

*   **Next.js App Router:** The application uses the Next.js App Router for all navigation and routing. This file-system-based router allows for intuitive organization of pages and layouts.
*   **React Server Components (RSC):** By default, components are rendered on the server. This is a key architectural choice that significantly improves performance by reducing the client-side JavaScript bundle size. Server Components fetch data and render the page structure on the server, streaming the final HTML to the client for a faster Time to First Byte (TTFB) and First Contentful Paint (FCP).

### 1.3. Data & Services Layer

This layer is responsible for all data storage, retrieval, and business logic. The architecture is designed with a flexible, two-stage approach to facilitate rapid prototyping while providing a clear path for a production-ready deployment.

*   **Current State (Placeholder Data):** In its initial version, the system operates using static placeholder data. This data is defined in TypeScript files (e.g., `src/lib/placeholder-data.ts`) and is imported directly by Server Components during server-side rendering. This approach allows the UI and core application logic to be developed and tested independently of a live database backend.
*   **Future State (Firebase Integration):** The system is architected to be "backend-ready." The placeholder data services can be seamlessly swapped out with API calls to a robust backend powered by Firebase.
    *   **Firebase Authentication:** Will be used to manage secure user registration and login, ensuring that only authorized personnel can access the application.
    *   **Firestore Database:** A scalable, real-time NoSQL database that will be used to store all application data in collections (e.g., `users`, `workers`, `expenses`, `inventory`). This will enable real-time data synchronization and persistence.

## 2. Data Flow

The flow of data within the system is designed to be efficient and unidirectional, aligning with modern web development best practices.

1.  A user makes a request by navigating to a URL (e.g., `/workers`).
2.  The Next.js server receives the request and maps it to the appropriate page component.
3.  The Server Component for that page fetches the necessary data from the **Data & Services Layer** (currently, the placeholder data files).
4.  The server renders the component into HTML, which is then streamed to the user's browser.
5.  The browser displays the page. Any client-side React components (e.g., interactive dialogs or dynamic charts) then "hydrate" to become fully interactive.
6.  When a user performs an action that modifies data (such as adding a new worker through a form), a client-side component captures the input. In the current implementation, this simulates a data update. In the future state, this would trigger a secure API call to update the corresponding document in the Firestore database.

## 3. Component Design

The user interface is constructed using a **component-based design methodology**, which promotes reusability and maintainability.

*   **UI Primitives:** The foundation of the UI is built with low-level, unstyled components from **ShadCN UI** (e.g., `Button`, `Card`, `Input`, `Table`).
*   **Composite Components:** These primitives are assembled into more complex, application-specific components (e.g., `AddWorkerDialog`, `MonthlySummaryChart`, `StatCard`). These components encapsulate specific pieces of functionality.
*   **Page Components:** Each page in the application is a container component that organizes and arranges various composite components to create the final user view.
*   **Layout Components:** High-level, reusable components like the `Header` and `SidebarNav` provide a consistent structure and navigation experience across all pages of the application.

This modular approach ensures that the codebase is well-organized, easy to debug, and simple to extend with new features.

## 4. Database Design

While the current version uses placeholder data, the database schema is designed to be ready for implementation in a NoSQL database like Firestore. The data is structured into logical collections.

*   **`workers`:** Stores information about each employee, including their name, role, and salary.
*   **`attendance`:** A log of daily attendance records, linking a worker to a specific date and their status (Present/Absent).
*   **`inventory`:** Contains records for each item in stock, including its name, category (Feed/Medicine), quantity, unit, and cost per unit.
*   **`expenses`:** A collection of all financial expenditures, detailing the date, category, description, and amount of each expense.

Each document within these collections would have a unique ID, and relationships (such as between `attendance` and `workers`) are managed using these IDs.

## 5. Deployment

The application is configured for easy deployment on modern cloud infrastructure. The presence of the `apphosting.yaml` file indicates that the system is optimized for **Firebase App Hosting**. This managed hosting service provides a scalable, secure, and performant environment for deploying Next.js applications, complete with features like automatic builds, global CDN, and easy integration with the broader Firebase ecosystem.
