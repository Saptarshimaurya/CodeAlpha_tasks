# My Apps

A collection of three small React apps built with [Vite](https://vitejs.dev/):

1. **Flashcard Quiz App** — study flashcards with flip-to-reveal answers, plus add/edit/delete support.
2. **Random Quote Generator** — displays a random quote on load, with a button to fetch a new one.
3. **Fitness Tracker** — logs daily steps and workouts, with a dashboard showing progress bars and a 7-day calories chart.

All three share a dark, minimalist UI theme.

## Tech stack

- React (via Vite)
- [Recharts](https://recharts.org/) — used by the Fitness Tracker for the weekly chart

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Run the dev server

```bash
npm run dev
```

Vite will print a local URL (usually `http://localhost:5173`) — open it in your browser.

## Switching between apps

By default, `src/App.jsx` renders one app at a time. Open `src/App.jsx` and import whichever app you want to view:

```jsx
import FlashcardQuizApp from "./flashcard-quiz-app-dark";

function App() {
  return <FlashcardQuizApp />;
}

export default App;
```

Swap the import and component name to `RandomQuoteGenerator` (from `./random-quote-generator`) or `FitnessTrackerApp` (from `./fitness-tracker-app`) to view the other two. Save the file and the browser will refresh automatically.

### Optional: view all three with a menu

Replace `src/App.jsx` with:

```jsx
import { useState } from "react";
import FlashcardQuizApp from "./flashcard-quiz-app-dark";
import RandomQuoteGenerator from "./random-quote-generator";
import FitnessTrackerApp from "./fitness-tracker-app";

function App() {
  const [active, setActive] = useState("flashcards");

  return (
    <div>
      <div style={{ display: "flex", gap: 8, padding: 12, background: "#1B1B1B" }}>
        <button onClick={() => setActive("flashcards")}>Flashcards</button>
        <button onClick={() => setActive("quotes")}>Quotes</button>
        <button onClick={() => setActive("fitness")}>Fitness</button>
      </div>

      {active === "flashcards" && <FlashcardQuizApp />}
      {active === "quotes" && <RandomQuoteGenerator />}
      {active === "fitness" && <FitnessTrackerApp />}
    </div>
  );
}

export default App;
```

This adds simple tab buttons to switch between all three apps without editing code each time.

## Project structure

```
src/
├── App.jsx                       # Entry point — controls which app renders
├── flashcard-quiz-app-dark.jsx   # Task 1: Flashcard Quiz App
├── random-quote-generator.jsx    # Task 2: Random Quote Generator
├── fitness-tracker-app.jsx       # Task 3: Fitness Tracker App
├── main.jsx
└── index.css
```

## Notes

- Data in all three apps is stored in React state only (in-memory). Refreshing the page resets it — there's no local storage or backend wired up yet.
- The Fitness Tracker requires `recharts`, already listed in `package.json`.
