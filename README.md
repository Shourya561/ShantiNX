# ShantiNX Billing & Inventory System

A modern, full-stack inventory management and billing application built with React, Tailwind CSS, and Firebase.

## 🚀 How to Run Locally (Windows/Mac/Linux)

Follow these steps to get the project running on your local machine:

### 1. Prerequisites
- **Node.js**: Download and install the LTS version from [nodejs.org](https://nodejs.org/).
- **Terminal**: Command Prompt, PowerShell, or Git Bash.

### 2. Setup
1. **Extract the Project**: Unzip the exported project folder.
2. **Open Terminal**: Navigate to the project directory in your terminal.
3. **Install Dependencies**:
   ```bash
   npm install
   ```

### 3. Running the App
1. **Start Development Server**:
   ```bash
   npm run dev
   ```
2. **View in Browser**: Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Build as a Windows App (.exe)
If you want to create a standalone Windows application:
1. **Build the App**:
   ```bash
   npm run electron:build
   ```
2. **Find the Installer**: Once the build finishes, look in the `release/` folder for a file ending in `.exe` (e.g., `ShantiNX Billing & Inventory Setup 0.0.0.exe`).
3. **Install**: Run that `.exe` to install the app on your Windows PC.

### 5. Setup on GitHub (Build .exe automatically)
You can use GitHub to automatically build your `.exe` file whenever you update your code:
1. **Create a GitHub Repository**: Upload your project to a new repository on GitHub.
2. **Push a Tag**: To trigger a build and create a "Release", run these commands in your terminal:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. **Download from GitHub**: Go to the "Releases" section of your GitHub repository. You will find the `.exe` file there, ready for download and testing!

---

## 🛠️ Project Details

### 🔐 Authentication
**Note:** Authentication has been temporarily disabled for testing purposes. 
- The app automatically logs you in as an "Admin User".
- Firestore Security Rules have been set to public (`allow read, write: if true`).
- To re-enable security, you will need to update `firestore.rules` and revert the auth bypass in `src/App.tsx`.

### 🔥 Firebase Integration
The app is pre-configured to connect to your Firebase project using the settings in `firebase-applet-config.json`. 

### 📦 Key Technologies
- **Frontend**: React 19, Vite, Tailwind CSS 4.
- **Backend**: Firebase Firestore & Authentication.
- **Icons**: Lucide React.
- **Animations**: Motion (Framer Motion).

## 📜 Available Scripts
- `npm run dev`: Starts the development server on port 3000.
- `npm run build`: Builds the app for production in the `dist/` folder.
- `npm run lint`: Runs TypeScript type checking.
- `npm run preview`: Previews the production build locally.
