

# EventPro

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

**EventPro** is a comprehensive, all-in-one mobile and web application designed to unify the entire event lifecycle. From initial concept and ticketing to real-time team collaboration and post-event analytics, EventPro serves as the central command center for organizers, attendees, and vendors, eliminating the chaos of fragmented tools.

---

## Table of Contents

- [About The Project](#about-the-project)
  - [Built With](#built-with)
  - [Key Features](#key-features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Testing](#testing)
- [License](#license)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

---

## About The Project

Event planning is often a complex juggling act of spreadsheets, emails, and disconnected messaging apps. EventPro solves this by consolidating all essential tools into a single, intuitive platform.

This project aims to bridge the gap between planning and execution, providing a seamless experience for all stakeholders.

**Key Pain Points Solved:**

- **Fragmented Communications:** No more lost information across email, Slack, and WhatsApp.
- **Manual Processes:** Automates registration, check-in, and feedback collection.
- **Disconnected Data:** Centralizes budgets, guest lists, and task checklists.
- **Limited Visibility:** Provides real-time dashboards for tracking attendance, revenue, and engagement.

### Built With

This project is built on a robust, modern tech stack to ensure scalability, security, and a seamless user experience.

- **Mobile Frontend (iOS & Android):** [React Native](https://reactnative.dev/) with [Expo](https://expo.dev/)
- **Web Frontend:** [React.js](https://reactjs.org/)
- **Backend:** [Node.js](https://nodejs.org/) with [Express.js](https://expressjs.com/)
- **API:** RESTful API
- **Database:** [PostgreSQL](https://www.postgresql.org/) (Primary)
- **Caching (Optional):** [Redis](https://redis.io/)
- **Cloud Hosting:** [AWS](https://aws.amazon.com/) or [Azure](https://azure.microsoft.com/)
- **Authentication:** OAuth 2.0 (Google, Facebook) & JWT
- **Payment Processing:** [Stripe](https://stripe.com/) or [PayPal](https://www.paypal.com/)

### Key Features

#### For Organizers
- **Event Creation Wizard:** Quick setup with customizable templates, recurring events, and detailed fields.
- **Organizer Dashboard:** Real-time analytics on ticket sales, attendee counts, and revenue.
- **Team Collaboration:** Shared task lists (Checklists), centralized document storage (run sheets, floorplans), and team chat.
- **Vendor & Sponsor Tools:** Dedicated portals for managing external partners and lead capture.

#### For Attendees
- **Frictionless Registration:** Customizable forms, secure payment processing, and automated confirmations.
- **Personalized Experience:** In-app messaging, live polls, personalized schedules with session bookmarking, and speaker profiles.
- **Digital Networking:** Connect with other attendees and interact with speakers directly through the app.

#### For Vendors & Sponsors
- **Visibility:** Showcase services or brand through dedicated profiles.
- **Lead Generation:** Capture and manage leads directly via the app.
- **Direct Communication:** Maintain clear, direct communication with event organizers.

---

## Getting Started

To get a local copy up and running, follow these steps.

### Prerequisites

Make sure you have the following installed on your system:

- **Node.js:** (v16.0.0 or later)
- **npm** or **yarn**
- **PostgreSQL:** (v13.0 or later)
- **Expo CLI:** For mobile development `npm install -g expo-cli`
- **Git**

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/eventpro.git
    cd eventpro
    ```

2.  **Install server dependencies:**
    ```sh
    cd server
    npm install
    ```

3.  **Install web client dependencies:**
    ```sh
    cd ../client-web
    npm install
    ```

4.  **Install mobile client dependencies:**
    ```sh
    cd ../client-mobile
    npm install
    ```

5.  **Set up the database:**
    - Create a PostgreSQL database for the project.
    - Run the migration scripts (if applicable) to set up the schema.
    ```sh
    cd ../server
    npm run migrate
    ```

### Environment Variables

Create a `.env` file in the `server` root directory and add the following variables. Adjust the values according to your local and production environment.

**Example `.env` for `server/`:**
```
PORT=5000
NODE_ENV=development

# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=eventpro_db

# JWT Secret
JWT_SECRET=your_super_secret_jwt_key

# OAuth (Example)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Payment Processing (Stripe)
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

# Email Service
EMAIL_HOST=smtp.your-email-host.com
EMAIL_USER=your-email@example.com
EMAIL_PASSWORD=your-email-password

# Cloud Storage (AWS S3)
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=us-east-1
AWS_BUCKET_NAME=eventpro-assets
```

---

## Project Structure

The repository is organized to clearly separate the different parts of the application.

```text
eventpro/
├── client-mobile/         # React Native (Expo) mobile application
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── screens/      # App screens (Dashboard, EventList, Profile, etc.)
│   │   ├── navigation/   # Stack and Tab navigators
│   │   ├── services/     # API calls and backend communication
│   │   ├── context/      # Global state management (React Context or Redux)
│   │   └── utils/        # Helper functions and constants
│   ├── assets/           # Images, fonts, and static files
│   └── App.js            # Main entry point
├── client-web/           # React.js web application for organizers & admins
│   ├── src/
│   │   ├── components/
│   │   ├── pages/        # Admin pages (Dashboard, Event Manager, Vendor Manager)
│   │   ├── routes/       # React Router configuration
│   │   ├── hooks/        # Custom React hooks
│   │   └── services/     # API calls
│   └── public/
├── server/               # Node.js/Express backend
│   ├── src/
│   │   ├── config/       # Configuration files (DB, Passport, Stripe)
│   │   ├── models/       # Database models (User, Event, Registration, Vendor)
│   │   ├── controllers/  # Business logic for API routes
│   │   ├── routes/       # API route definitions
│   │   ├── middleware/   # Custom middleware (Auth, Validation, Error Handling)
│   │   └── utils/        # Utility functions and helpers
│   ├── migrations/       # Database schema migrations
│   ├── seeds/            # Seed data for development
│   └── app.js            # Main application entry
└── docker-compose.yml    # For local development with Docker (Optional)
```

---

## Usage

### Running the Application Locally

1.  **Start the Backend Server:**
    From the `server` directory:
    ```sh
    npm start
    ```
    The server will run at `http://localhost:5000`.

2.  **Start the Web Client:**
    From the `client-web` directory:
    ```sh
    npm start
    ```
    The web app will run at `http://localhost:3000`.

3.  **Start the Mobile Client:**
    From the `client-mobile` directory:
    ```sh
    expo start
    ```
    You can then scan the QR code with the Expo Go app on your mobile device or run it in an emulator.

---

## Roadmap

The development of EventPro follows a phased approach:

- [x] **Phase 1: Planning & Definition** - Requirements gathering and architecture design.
- [x] **Phase 2: Design** - UI/UX prototypes and wireframes.
- [ ] **Phase 3: Core Development (MVP)** - Building fundamental features:
    - User Authentication (Registration, Login)
    - Event Creation and Management (CRUD)
    - Registration and Ticketing System
    - Basic Organizer Dashboard
- [ ] **Phase 4: Enhancement & Testing** - Implementing advanced features and rigorous QA.
    - Team Collaboration Tools (Checklists, Document Sharing)
    - Vendor & Sponsor Portals
    - Real-time Analytics and Reporting
- [ ] **Phase 5: Launch & Deployment** - Deployment to App Stores and Web hosting.
- [ ] **Phase 6: Post-Launch Evaluation** - Iterative improvements based on user feedback.

---

## Contributing

We welcome contributions from the community! Please follow these steps to contribute:

1.  Fork the Project.
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the Branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

For major changes, please open an issue first to discuss what you would like to change. Please ensure to update tests as appropriate.

---

## Testing

We use the following testing frameworks:

- **Backend:** [Jest](https://jestjs.io/) & [Supertest](https://github.com/visionmedia/supertest)
- **Frontend (React):** [React Testing Library](https://testing-library.com/react) & Jest

To run tests:

```sh
# Backend
cd server
npm test

# Web Client
cd client-web
npm test
```

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Contact

**Project Lead:** [Your Name]
**Email:** your.email@example.com
**Project Link:** [https://github.com/your-username/eventpro](https://github.com/your-username/eventpro)

---

## Acknowledgements

- [React Native](https://reactnative.dev/) for enabling cross-platform mobile development.
- [Expo](https://expo.dev/) for simplifying the React Native development experience.
- [Stripe](https://stripe.com/) for secure and seamless payment processing.
- [PostgreSQL](https://www.postgresql.org/) for its powerful and reliable database capabilities.
- All open-source contributors who make projects like this possible.
