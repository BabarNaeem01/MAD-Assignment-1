# Taj Mahal Restaurant App

## Project Overview

The **Taj Mahal Restaurant App** is a full-stack, cross-platform mobile application built using **React Native** and **Expo**. It serves as a comprehensive system for handling customer orders, table reservations, and administrative order management.

### Key Features
Based on the provided system diagrams and technical specifications, the application facilitates:
1. **Customer Place Order Flow:** Allows patrons to easily browse the menu and place food orders.
2. **Table Reservation Flow:** Enables customers to reserve dining tables in advance.
3. **Admin Order Management:** Provides a backend interface for restaurant staff to track, manage, and fulfill incoming orders.

### Tech Stack
The project is set up as a monorepo containing both the React Native frontend and a custom Node.js backend.
- **Frontend:** React Native, Expo Router, Expo Web Browser
- **Backend Server:** Node.js, Express.js
- **Styling / UI:** React Native Reanimated, Expo Symbols, Expo Glass Effect

### Documentation
This project includes accompanying documentation to help understand the system design:
- **SRS Document (**`SRS Document - Taj Mahal Restaurant App-Final.pdf`**):** Details the system requirements and specifications.
- **UML Sequence Diagrams (**`*.png`**):** Visualizes the specific operational flows (e.g., placing an order, table reservations, and admin order management).

---

## How to Run the Project

Follow these steps to set up and run the application locally on your machine.

### Prerequisites
- [Node.js](https://nodejs.org/) installed (v18 or higher recommended).
- [npm](https://www.npmjs.com/) installed.
- The Expo Go app on your physical mobile device, or an iOS Simulator / Android Emulator.

### 1. Extract and Navigate to the Project Folder
If you haven't unzipped the project code yet, extract `TAJMAHAL.zip` and navigate into the main project directory:
```bash
unzip TAJMAHAL.zip
cd "Taj-Mahal (2)"
```

### 2. Install Dependencies
Install all the required npm packages for both the frontend and backend:
```bash
npm install
```

### 3. Environment Variables
You may need to configure environment variables for your server port (e.g., in a `.env` file).

### 4. Running the Backend Server
Start the Express backend server (by default, it will hot-reload using `tsx`):
```bash
npm run server:dev
```
*Note: Make sure to keep this terminal running.*

### 5. Running the Frontend (Expo)
Open a new terminal window, navigate to the `Taj-Mahal (2)` folder, and start the Expo development server:
```bash
npx expo start
```
A QR code will appear in the terminal. You can scan it with the **Expo Go** app on your phone to run the application, or press `i` to open it in an iOS simulator, or `a` to open it in an Android emulator.

---

## Additional Commands

- `npm run server:build`: Build the backend server for production using esbuild.
- `npm run expo:static:build`: Create a static build of the Expo app.
- `npm run lint`: Run ESLint to find any issues.
- `npm run lint:fix`: Automatically fix ESLint warnings/errors.
