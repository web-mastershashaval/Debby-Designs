# Debby Designs

A modern, responsive portfolio and product showcase website built with React and Vite.

## 🚀 Features

- **Responsive Design**: Optimized for all screen sizes.
- **Modern UI**: Stylish components using Tailwind CSS and React Bootstrap.
- **Modular Architecture**: Clean and manageable code structure.
- **Vercel Optimized**: Configured for seamless deployment on Vercel.

## 🛠️ Tech Stack

- **Framework**: [React](https://reactjs.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) & [React Bootstrap](https://react-bootstrap.github.io/)
- **Icons**: [React Icons](https://react-icons.github.io/react-icons/)

## 📦 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/web-mastershashaval/Debby-Designs.git
   cd Debby-Designs
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Start the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

### Building for Production

To create a production build:
```bash
npm run build
# or
yarn build
```

## 🔧 Recent Fixes

### Case-Sensitivity Build Issue
Fixed a critical build error on Vercel caused by a case-sensitivity mismatch. `src/App.jsx` was importing `Home.jsx` but the file was named `home.jsx`. Since Vercel uses a case-sensitive file system, the build failed.

- **Status**: Fixed
- **Action**: Renamed `src/pages/home.jsx` to `src/pages/Home.jsx`.
