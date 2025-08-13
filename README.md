# 📚 Online Library Management System

A modern, feature-rich Online Library Management System built with React.js, Redux Toolkit, and Tailwind CSS. This application provides a comprehensive solution for managing digital libraries with an intuitive user interface and robust functionality.

![Library Management System](https://img.shields.io/badge/React-18.3.1-blue) ![Redux](https://img.shields.io/badge/Redux-Toolkit-purple) ![Tailwind](https://img.shields.io/badge/Tailwind-CSS-cyan) ![Vite](https://img.shields.io/badge/Vite-5.4.1-yellow)

## 🌟 Features

### Core Functionality
- *📖 Book Browsing*: Browse through an extensive collection of books with intuitive navigation
- *🔍 Advanced Search*: Search books by title, author, or category with real-time filtering
- *📝 Book Management*: Add new books to the library with detailed information
- *📊 Category Filtering*: Filter books by genres including Fiction, Non-Fiction, Fantasy, Crime, and Science
- *⭐ Rating System*: View and manage book ratings to help users make informed choices
- *📱 Responsive Design*: Fully responsive interface that works seamlessly across all devices
- *🎨 Modern UI/UX*: Clean, intuitive interface built with Tailwind CSS
- *🚀 Fast Performance*: Optimized with Vite for lightning-fast development and build times

### User Experience
- *🏠 Landing Page*: Welcoming home page with featured books and navigation
- *📚 Detailed Book Views*: Comprehensive book detail pages with descriptions, ratings, and metadata
- *🗂 Category Organization*: Well-organized book categories for easy discovery
- *❌ Error Handling*: Robust error handling with custom 404 pages
- *🧭 Intuitive Navigation*: Smooth navigation between different sections of the application

## 🏗 Architecture & Technology Stack

### Frontend Technologies
- *React 18.3.1*: Modern React with hooks and functional components
- *Redux Toolkit 2.2.7*: Efficient state management with modern Redux patterns
- *React Router DOM 6.26.1*: Client-side routing for single-page application experience
- *Tailwind CSS 3.4.10*: Utility-first CSS framework for rapid UI development
- *Vite 5.4.1*: Next-generation frontend tooling for fast development

### UI & Icons
- *FontAwesome*: Comprehensive icon library for enhanced visual appeal
- *React Icons 5.3.0*: Popular icon library with extensive icon collections
- *Custom Assets*: Curated images and graphics for book covers and UI elements

### Development Tools
- *ESLint*: Code linting for maintaining code quality and consistency
- *PostCSS & Autoprefixer*: CSS processing for cross-browser compati
- React.js: JavaScript library for building user interfaces.
- Redux: State management library for React applications.
- Tailwind CSS: Utility-first CSS framework for styling.
- React Router: Library for handling routing in React applications.
- nanoid: Library for generating unique IDs.
- Vite: Development tool that provides a fast build and development environment for modern web projects.

## Folder Structure
online-library-management/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── BookCard.js
│   │   ├── Booksdata.js
│   │   ├── Categories.js
│   │   ├── Footer.js
│   │   ├── Navbar.js
│   │   ├── Searchfield.js
│   │   └── Tabbutton.js
│   ├── pages/
│   │   ├── AddBookPage.js
│   │   ├── BookDetailPage.js
│   │   ├── BrowseBookPage.js
│   │   ├── ErrorPage.js
│   │   └── HomePage.js
│   ├── store/
│   │   ├── index.js
│   ├── utils/
|   |   |__bookSlice.js
|   |   |
│   │   ├── mockData.js
│   ├── App.js
│   ├── index.js
│   └── ...
└── package.json

## Running application

- 1.Clone repository
- 2.navigate to the folder
- 3.npm install 
- 4.npm run dev