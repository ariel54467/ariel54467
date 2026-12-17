# Ariel Arella Sugandik · 何玉屏

I study Electrical Engineering and Computer Science at **National Tsing Hua University** in Hsinchu, Taiwan. I expect to graduate in 2027 and am looking for **software engineering, applied ML, and robotics internships**.

I build tools for decisions I care about, from when to pit in a race to which lecture slide to revisit before an exam.

[LinkedIn](https://www.linkedin.com/in/ariel-arella/) · [Try PitWall AI](https://ariel54467.github.io/F1-PitWall-AI/) · [Open FinanceTracker](https://financetracker-56832.web.app/)

## Selected projects

### [PitWall AI](https://github.com/ariel54467/F1-PitWall-AI) · Race strategy and live telemetry

**Python · LightGBM · FastAPI · React · TypeScript**

PitWall compares pit stops by estimating the time lost on each tyre stint and adding the cost of each stop. The simulator precomputes costs by starting lap and stint length so it can search every valid plan with up to three stops.

On held-out 2026 races, the tyre model had a mean absolute error of **0.639 seconds per lap**, down from 0.676 for the linear baseline.

[Explore the strategy search](https://github.com/ariel54467/F1-PitWall-AI/blob/main/backend/app/ml/strategy.py) · [Compare model results](https://github.com/ariel54467/F1-PitWall-AI#results) · [Set up live telemetry](https://github.com/ariel54467/F1-PitWall-AI#live-race-engineer)

### [Stress Buddies](https://github.com/ariel54467/Stress-Buddies) · Bilingual lecture search

**Python · FastAPI · Next.js · Qwen3**

Students can trace a quiz answer back to the slide that supports it. Across 126 questions in English, Traditional Chinese, and a mix of both, Qwen3 embeddings ranked a correct slide first **89.7%** of the time. Keyword search with BM25 scored 61.1% on the same three lectures.

[Try a sample lecture](https://github.com/ariel54467/Stress-Buddies#try-a-sample-lecture) · [See results by language](https://github.com/ariel54467/Stress-Buddies/blob/main/reports/results/notes_retrieval_results.md)

### [FinanceTracker](https://github.com/ariel54467/Finance-Tracker) · Multi-currency budgeting

**React · Firebase · Vitest**

How much can I spend today if rent is due next week? FinanceTracker accounts for bills, debt payments, and savings goals, then caps daily spending using the remaining monthly budget. The calculation runs in the browser and works offline after the first load.

[Preview with sample data](https://github.com/ariel54467/Finance-Tracker#preview-with-sample-data) · [Inspect the calculation](https://github.com/ariel54467/Finance-Tracker/blob/main/src/utils/coach.js)

## Robotics and simulation

In **NVIDIA Isaac Sim**, I compared inverse kinematics and RMPflow on robot-arm tasks. I measured reachability, payload handling, and pick-and-place success separately to see where each controller struggled.

## More work

- **[Chatterly](https://github.com/ariel54467/Web-Chatroom)** · [Database tests](https://github.com/ariel54467/Web-Chatroom/blob/main/tests/database.test.mjs) check that retries leave one message and removed members lose access to chat history and files.
- **[Chatbot Arena analysis](https://github.com/ariel54467/pba-project-group-3/blob/main/docs/article.md)** · Our NTHU team analyzed 25,878 comparisons in R and found no clear advantage for replies displayed on the left.
- **[Allegro Pacman](https://github.com/ariel54467/Allegro-Pacman)** · A C hackathon project with [grid-based pathfinding](https://github.com/ariel54467/Allegro-Pacman/blob/main/Allegro_pacman/Src/map.c) and collision debugging.
