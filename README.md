# AuraLens Beauty Analysis

> Wellness prototype, not a diagnostic tool. The camera-based outputs and nutrition or skincare suggestions have not been established as clinically valid. Do not use them to diagnose a condition or make treatment decisions. Use consenting test participants and avoid collecting or retaining face images unnecessarily.

AuraLens is a modern, high-performance beauty and wellness analysis platform built with Next.js 15, React 19, and Tailwind CSS 4. It leverages real-time computer vision and data-driven insights to provide personalized nutrition and skincare synergy recommendations.

## Core Features

*   **Real-time Analysis (CameraMatrix):** Integration with `react-webcam` for live facial and skin analysis.
*   **Comprehensive Wellness Dashboard (DashboardHub):** A centralized view of beauty metrics, history, and progress tracking.
*   **Nutrition Insights:** Personalized dietary recommendations aimed at improving skin health and overall glow.
*   **Product Synergy (SynergySheet):** Analysis of how different skincare products and ingredients work together for your specific skin type.
*   **Onboarding Flow:** A guided experience to tailor the analysis to individual user goals and preferences.
*   **Multilingual Support:** Built-in translation engine for global accessibility.

## Tech Stack

*   **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
*   **UI Library:** [React 19](https://react.dev/)
*   **Styling:** [Tailwind CSS 4](https://tailwindcss.com/) with `postcss`
*   **Animations:** [Framer Motion](https://www.framer.com/motion/)
*   **Icons:** [Lucide React](https://lucide.dev/)
*   **Type Safety:** [TypeScript](https://www.typescriptlang.org/) & [Zod](https://zod.dev/)
*   **Camera Integration:** `react-webcam`

## Project Structure

```text
src/
├── app/               # Next.js App Router (pages, layouts, api)
│   ├── api/           # Backend API routes
│   ├── history/       # Past analysis results
│   ├── onboarding/    # User setup flow
│   └── page.tsx       # Landing page / Main entry
├── components/
│   └── auralens/      # Core feature components
│       ├── CameraMatrix      # Webcam and visual analysis
│       ├── DashboardHub      # Central user dashboard
│       ├── NutritionInsights # Dietary recommendations
│       ├── SynergySheet      # Product compatibility
│       └── VanityHub         # Profile and beauty metrics
├── lib/               # Shared utilities
│   ├── db.ts          # Database/Storage logic
│   ├── translations.ts # Localization support
│   └── utils.ts       # Helper functions
```

## Getting Started

### Prerequisites

*   Node.js 20 or later
*   npm or yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/surazy/auralens-beauty-analysis.git
    cd auralens-beauty-analysis
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Run the development server:
    ```bash
    npm run dev
    ```

4.  Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Scripts

*   `npm run dev`: Starts the development server.
*   `npm run build`: Compiles the application for production.
*   `npm run start`: Runs the built application.
*   `npm run lint`: Checks for linting errors using ESLint.

## Development Note

This project uses a custom version of Next.js with specific internal guides. Refer to the documentation in `node_modules/next/dist/docs/` and the rules defined in `AGENTS.md` for advanced development guidelines.
