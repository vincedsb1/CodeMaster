![Mockups](public/Mockups.png)

# CodeMaster

**CodeMaster** is a gamified, offline-first Progressive Web Application (PWA) designed to help developers master technical concepts through interactive quizzes. Built with **Vue 3**, **TypeScript**, and **Vite**, it offers a modern mobile-first experience with comprehensive progress tracking.

> **Note:** The application interface is currently in French 🇫🇷.

## ✨ Key Features

- **🎮 Gamification System**
  - Earn XP for every correct answer.
  - Maintain daily streaks ("Série") to boost engagement.
  - Unlock unique badges based on performance and milestones.
  - **Daily Challenge:** Special mode with double XP rewards.

- **📊 Comprehensive Statistics**
  - Visual progress tracking with [Chart.js](https://www.chartjs.org/).
  - Track average scores, total quizzes played, and best performances.
  - Detailed history of past sessions.

- **📱 Modern User Experience**
  - **Mobile-First:** Optimized for touch devices with a responsive layout.
  - **PWA Support:** Installable on devices for a native-like feel.
  - **Animations:** Smooth transitions and celebratory effects (Confetti).

- **💾 Robust Persistence**
  - **Offline-First:** Uses **IndexedDB** to store all data locally.
  - **Data Management:** Import/Export functionality for question sets (JSON format).
  - **Session Resume:** Automatically save and resume incomplete quiz sessions.

## 🛠️ Tech Stack

- **Core:** [Vue 3](https://vuejs.org/) (Composition API, `<script setup>`)
- **Build Tool:** [Vite 7](https://vitejs.dev/)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/) (Strict Mode)
- **State Management:** [Pinia](https://pinia.vuejs.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Storage:** Native IndexedDB (Repository Pattern)
- **Routing:** [Vue Router 4](https://router.vuejs.org/)
- **Icons:** [Phosphor Icons](https://phosphoricons.com/)

## 🚀 Getting Started

### Prerequisites

- Node.js (v20 or higher recommended)
- npm

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/codemaster.git
    cd codemaster
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Start the development server:**
    ```bash
    npm run dev
    ```
    Access the app at `http://localhost:5174`.

## 🏗️ Building for Production

To create an optimized production build:

```bash
npm run build
```

The output will be in the `dist/` directory. You can preview it locally using:

```bash
npm run preview
```

## 🧪 Testing

- **Unit Tests (Vitest):**
    ```bash
    npm run test:unit
    ```

- **End-to-End Tests (Playwright):**
    ```bash
    npm run test:e2e
    ```

## 📂 Project Structure

```
src/
├── components/   # Reusable UI components (Common, Quiz, Stats, etc.)
├── composables/  # Shared logic (Vue Composables)
├── db/           # IndexedDB configuration and Repositories
├── logic/        # Core game logic (Scoring, Gamification)
├── router/       # Route definitions
├── stores/       # Pinia state stores (Data, Quiz, Stats)
├── types/        # TypeScript interfaces and models
├── views/        # Page-level components
└── App.vue       # Root component
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.