# QuizFlow 🧠

A professional, dark-themed General Knowledge Quiz desktop app built with Python and Tkinter — no external dependencies required.

---

## Features

- **15-question bank** — randomly shuffled every game, no repeated questions
- **Flexible game length** — choose 5, 10, or 15 questions per session
- **Multiple choice** — 4 options per question, answer order shuffled each round
- **Instant feedback** — correct answer highlights green, wrong highlights red, auto-advances after 1.8s
- **Live score tracker** — updates in real time as you answer
- **Progress bar** — visual indicator of how far through the quiz you are
- **Results screen** — final score, percentage, and performance grade
- **Play Again / Home** — jump straight back in without restarting

---

## Performance Grades

| Score       | Grade              |
|-------------|--------------------|
| 100%        | 🏆 Perfect!         |
| 80% – 99%   | 🌟 Excellent!       |
| 60% – 79%   | 👍 Good Job!        |
| 40% – 59%   | 📚 Keep Practicing  |
| Below 40%   | 💪 Try Again!       |

---

## Tech Stack

| Layer    | Technology         |
|----------|--------------------|
| Language | Python 3.x         |
| GUI      | Tkinter (built-in) |
| Logic    | If-Else, Variables, Control Flow |

---

## Getting Started

### Prerequisites

- Python 3.6 or higher
- No additional packages needed — Tkinter ships with Python

### Installation

```bash
# Clone the repository
git clone https://github.com/nduprincekc/quizflow.git

# Navigate into the project folder
cd quizflow
```

### Run

```bash
python quiz.py
```

No `pip install`, no setup. Just run and play.

---

## How It Works

```
1. Welcome screen  →  select game length (5 / 10 / 15 questions)
2. Question screen →  pick one of 4 options
3. Feedback        →  green = correct, red = wrong (auto-advances in 1.8s)
4. Results screen  →  see your score, percentage, and grade
5. Play Again      →  reshuffles the question bank and starts fresh
```

---

## Project Structure

```
quizflow/
├── quiz.py       # Main application
└── README.md
```

---

## Key Concepts Demonstrated

- **If-Else logic** — evaluates user answers and determines correct/incorrect
- **Variables** — tracks score, current question index, and game state
- **Control Flow** — drives progression from welcome → question → results
- **Lists & Randomization** — shuffles question bank and answer options each session
- **Functions & OOP** — clean class-based architecture with separated concerns

---

## Author

**KC (Kenechukwu Nduaguba)**
Full-Stack Developer & AI Automation Engineer


---

## License

MIT License — free to use, modify, and distribute.
