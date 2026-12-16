# Hi, I’m Ariel Arella Sugandik

I’m an Electrical Engineering and Computer Science student at **National Tsing Hua University** in Hsinchu, Taiwan, with graduation expected in 2027. I’m looking for **software engineering, applied ML and robotics internships**.

My projects use data to answer practical questions, from when to pit during a race to which lecture to review before an exam.

[Connect on LinkedIn](https://www.linkedin.com/in/ariel-arella/) · [Try PitWall AI](https://ariel54467.github.io/F1-PitWall-AI/) · [Open FinanceTracker](https://financetracker-56832.web.app/)

## Selected projects

### [PitWall AI](https://github.com/ariel54467/F1-PitWall-AI) · Python, FastAPI, LightGBM, React, TypeScript

Should a driver pit now or stay out? PitWall combines a tyre model with a search over pit windows and compound choices. It also reads live UDP telemetry from the F1 game. On held-out 2026 races, the tyre model achieved **0.639 seconds mean absolute error per lap**, compared with 0.676 for a linear baseline.

[Compare the models](https://github.com/ariel54467/F1-PitWall-AI#results) · [Read the strategy code](https://github.com/ariel54467/F1-PitWall-AI/blob/main/backend/app/ml/strategy.py)

### [Stress Buddies](https://github.com/ariel54467/Stress-Buddies) · Python, Next.js, FastAPI, multilingual retrieval

Turn lecture slides into quizzes and check each answer against the original page. On **126 questions** in English, Chinese and a mix of both, Qwen3 embeddings ranked a correct slide first **89.7%** of the time, compared with **61.1%** for BM25.

[Try a sample lecture](https://github.com/ariel54467/Stress-Buddies#try-a-sample-lecture) · [Inspect the retrieval results](https://github.com/ariel54467/Stress-Buddies/blob/main/reports/results/notes_retrieval_results.md)

### [FinanceTracker](https://github.com/ariel54467/Finance-Tracker) · React, Firebase, Vitest

FinanceTracker turns balances, upcoming bills and savings goals into a daily spending limit across multiple currencies. The calculations run in the browser, and users can keep working offline after the first load.

[Preview with sample data](https://github.com/ariel54467/Finance-Tracker#preview-with-sample-data) · [Trace the calculation](https://github.com/ariel54467/Finance-Tracker/blob/main/src/utils/coach.js)

## More engineering work

- **[Chatterly](https://github.com/ariel54467/Web-Chatroom)** · A real-time messaging app with [database tests](https://github.com/ariel54467/Web-Chatroom/blob/main/tests/database.test.mjs) for duplicate sends and revoked access.
- **[Chatbot Arena analysis](https://github.com/ariel54467/pba-project-group-3/blob/main/docs/article.md)** · Our NTHU team used R to study whether screen position influenced 25,878 recorded votes.
- **[Allegro Pacman](https://github.com/ariel54467/Allegro-Pacman)** · A C hackathon project with [grid-based pathfinding](https://github.com/ariel54467/Allegro-Pacman/blob/main/Allegro_pacman/Src/map.c) and collision debugging.

I’ve also worked on robot-arm benchmarking in **NVIDIA Isaac Sim**, comparing inverse kinematics and RMPflow on reachability, payload and pick-and-place tasks.
