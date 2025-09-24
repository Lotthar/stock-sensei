# StockSensei

## Project Overview

**StockSensei** is a personalized stock portfolio simulator and learning hub for new investors. The application's goal is to demystify the world of finance by providing a risk-free environment to practice trading and a comprehensive platform to learn fundamental investing concepts.

The application is a full-stack project with a clear separation of concerns: a powerful backend API built with Java and Quarkus, and a modern, responsive frontend built with Vue.js and the Quasar framework.

### Key Features
* **Virtual Trading Simulator:** Create a virtual portfolio with a starting amount of simulated currency. Trade a variety of real-world stocks and ETFs using real-time or historical market data.
* **Performance Analytics:** Track your portfolio's performance with detailed charts and metrics, including gains/losses, sector allocation, and a comparison against market benchmarks.
* **Educational Content:** Access bite-sized lessons on core investing principles, from understanding financial statements to exploring different investment strategies.
* **Interactive Quizzes:** Test your knowledge with quizzes and challenges that encourage you to apply what you've learned in the simulator.
* **User Authentication:** Secure user accounts to save and track your progress over time.

---

## Technologies Used

### Backend
The backend is a RESTful API built with Java and the **Quarkus** framework. We chose Quarkus for its fast startup times and low memory footprint, which are ideal for cloud-native applications.

* **Language:** Java
* **Framework:** Quarkus
* **Database:** A relational database (e.g., PostgreSQL or MySQL) to store user data, portfolios, and transaction history.
* **API Data:** Market data APIs (e.g., IEX Cloud, Alpha Vantage) for fetching real-time stock information.

### Frontend
The frontend is a single-page application (SPA) built to be responsive and user-friendly, providing a smooth experience across desktop and mobile devices.

* **Framework:** Vue.js
* **UI/UX Framework:** **Quasar Framework**, which provides a rich set of pre-built components and is optimized for a unified development experience across all platforms.
* **State Management:** Pinia, the official state management library for Vue, to manage application data.
* **API Communication:** Axios for making HTTP requests to the backend API.

---

## Project Structure

The project is organized as a monorepo for simplified management, with the backend and frontend code living in separate directories: