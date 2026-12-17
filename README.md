# Kerala Colloquial Dictionary

## About the Project

Kerala Colloquial Dictionary is a MERN stack web application designed to document and explore colloquial Malayalam words and expressions used across different regions of Kerala.

Malayalam varies from district to district, with unique words, pronunciations, and expressions. This project aims to make these regional language differences easier to discover, understand, and preserve through a digital dictionary.

## Objectives

- Document regional Malayalam vocabulary.
- Make colloquial words easier to search and understand.
- Preserve Kerala's regional linguistic diversity.
- Provide a simple and user-friendly dictionary experience.

## Technology Stack

- Frontend: React.js, HTML, CSS, JavaScript
- Backend: Node.js, Express.js
- Database: MongoDB
- ODM: Mongoose
- Version Control: Git and GitHub

## Core Features

- Browse colloquial Malayalam vocabulary.
- Explore regional words and expressions.
- View word meanings and explanations.
- Search for words in the dictionary.
- Organize and manage dictionary data.

## Project Architecture

The application follows the MERN stack architecture:

1. React.js provides the user interface.
2. Node.js and Express.js handle backend operations and API requests.
3. MongoDB stores dictionary information.
4. Mongoose manages database models and interactions.

## Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB
- Git

### Clone the Repository

```bash
git clone https://github.com/aiswaryavj885/Kerala-Colloquial-Dictionary.git
```

```bash
cd Kerala-Colloquial-Dictionary
```

### Install Dependencies

Install frontend and backend dependencies separately:

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

### Environment Variables

Create a `.env` file in the backend directory and configure the required environment variables.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

### Run the Application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

The application will be available at the local URL provided by Vite.

*Note: Update the folder names, environment variables, and commands if your repository uses a different configuration.*

## Future Improvements

- Add audio pronunciation for regional words.
- Introduce district-wise vocabulary comparisons.
- Allow users to contribute new words.
- Improve search and filtering capabilities.
- Add automated testing and performance improvements.

## Learning Outcomes

This project provides practical experience in full-stack web development, REST API development, database integration, React.js application development, and version control using Git and GitHub.

## Repository

GitHub: https://github.com/aiswaryavj885/Kerala-Colloquial-Dictionary

## Author

Developed as a project to explore and preserve the linguistic diversity of Malayalam spoken across Kerala.
