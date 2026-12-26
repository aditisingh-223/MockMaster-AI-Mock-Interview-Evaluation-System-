# AI Interview Analyzer

AI Interview Analyzer is a smart, AI-powered mock interview platform designed to help Computer Science students and job seekers practice and improve their interview skills. By leveraging advanced web technologies, the platform provides real-time feedback on your performance, analyzing not just what you say, but how you present yourself.

## 🌟 Key Features

*   **Real-Time Facial Expression Analysis:** Uses `face-api.js` to track and analyze your facial expressions during the interview, providing feedback on your confidence, nervousness, and overall demeanor.
*   **Speech Recognition:** Automatically transcribes your spoken answers in real-time.
*   **Intelligent Answer Evaluation:** Utilizes Natural Language Processing (NLP) powered by the `natural` library to evaluate the relevance, completeness, and accuracy of your answers.
*   **Comprehensive Reports:** After your mock interview, generate and download detailed performance reports in Word (`.docx`) or Excel (`.xlsx`) formats.
*   **Modern, Responsive UI:** Built with a sleek, modern interface optimized for a distraction-free interview experience.

## 🛠️ Technology Stack

*   **Frontend:** Vanilla JavaScript, HTML5, CSS3, Vite (Bundler)
*   **Backend:** Node.js, Express.js
*   **AI & NLP:** `face-api.js` (Facial Recognition), `natural` (NLP)
*   **Utilities:** `uuid`, `docx`, `xlsx`, `concurrently`

## 🚀 Getting Started

### Prerequisites

*   **Node.js** (v14 or higher recommended)
*   **npm** (Node Package Manager)

### Installation

1.  **Clone the repository** (if you haven't already):
    ```bash
    git clone <your-repository-url>
    cd minor_project
    ```

2.  **Install the dependencies:**
    ```bash
    npm install
    ```

### Running the Application (Development Mode)

This project uses `concurrently` to run both the Vite frontend development server and the Node.js backend server simultaneously.

To start the application, simply run:

```bash
npm run dev
```

*   The **Frontend Client** will typically run on `http://localhost:5173`
*   The **Backend Server** will start on its configured port (check `server/index.js` for details).

#### Alternative Commands
*   Run only the frontend: `npm run dev:client`
*   Run only the backend: `npm run dev:server`

### Building for Production

To build the client application for production, run:

```bash
npm run build
```

This will generate the production-ready static files in the `dist/` directory. You can preview the production build using:

```bash
npm run preview
```

## 📂 Project Structure

```text
├── api/                  # Vercel Serverless functions (if applicable)
├── dist/                 # Production build output
├── public/               # Static assets (images, face-api models, etc.)
├── report/               # Directory for generated reports
├── scripts/              # Utility scripts
├── server/               # Node.js backend source code
│   └── index.js          # Express server entry point
├── src/                  # Frontend source code
│   ├── styles/           # CSS stylesheets
│   └── main.js           # Main JavaScript entry point
├── index.html            # Main HTML file
├── package.json          # Project metadata and dependencies
└── vite.config.js        # Vite bundler configuration
```

## 📝 License

This project is created as a minor project. All rights reserved.
