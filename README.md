# 🚪 Monty Hall Simulation

An interactive Python project to explore the famous **Monty Hall problem** through simulation.  
You can run the game in the **terminal**, and optionally visualize the results in a **Streamlit dashboard**.

The core question:

> “Is it really better to switch doors?”

## 🧩 Project Overview

In this project, you’ll simulate the classic **three-door game show puzzle**:

-   There are **3 doors**: behind one is a **car**, behind the others are **goats**.
-   You choose a door.
-   The host (who knows where the car is) opens another door that has a goat.
-   You’re given a choice:
    -   **Stay** with your original door
    -   or **Switch** to the remaining unopened door.

By running many simulations, you’ll see why:

-   **Staying** wins around ~33% of the time
-   **Switching** wins around ~66% of the time ✅

This project is a fun combination of **probability, simulation, and Python programming**.

## ⚙️ Project Structure

```bash
.
├── README.md               # Documentation (this file)
├── requirements.txt        # Project dependencies
└── src/
    ├── monty_hall.py       # Core Monty Hall simulation logic (CLI)
    └── app.py              # (Optional) Streamlit dashboard for visualization
```

## 💡 Requirements

-   Python **3.7+**
-   Basic to intermediate Python knowledge:

    -   functions
    -   loops
    -   lists
    -   random module

-   For the dashboard (optional):

    -   **Streamlit**

Install dependencies with:

```bash
pip install -r requirements.txt
```

## ▶️ Running the Project (Terminal)

Clone this repository and run the simulation script:

```bash
git clone git@github.com:Neurolla/monty_hall_simulation.git
cd monty_hall_simulation
python src/monty_hall.py
```

You can adjust the number of games inside `monty_hall.py` to see how the probabilities behave over many simulations.

## Learning Outcomes

By the completion of this project, you can expect to:

-   Enhance Python programming skills, with a focus on interactivity.
-   Develop a sound understanding of the Monty Hall problem and associated statistical principles.
-   Be proficient in writing tests.
-   Optionally, gain exposure to Streamlit - a powerful tool for creating interactive dashboards.

## 👩🏼‍💻 Author

**Vida 🍀**
_Exploring decision-making, probability and the mind — one Python project at a time._
