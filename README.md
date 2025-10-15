# websdk-react-16-example

A Hello World application using React 16.14.0 for testing the idmission-web-sdk package against React 16.

## Prerequisites

- Node.js (v12 or higher)
- npm or yarn

## Installation

```bash
npm install
```

## Running the Application

### Development Server

Start the development server on http://localhost:3000:

```bash
npm start
```

The browser will automatically open with the application running.

### Production Build

Create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
websdk-react-16-example/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── App.js              # Main App component
│   └── index.js            # Application entry point
├── package.json            # Dependencies and scripts
├── webpack.config.js       # Webpack configuration
└── README.md              # This file
```

## Technologies

- **React**: 16.14.0
- **React DOM**: 16.14.0
- **Webpack**: 5.89.0
- **Babel**: 7.23.0
- **idmission-web-sdk**: 2.3.112

## Purpose

This project is specifically set up with React 16 to backtest the idmission-web-sdk package for compatibility with React 16.x versions.
