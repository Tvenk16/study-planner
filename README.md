# Study Planner

A Python command line tool that turns my exam dates and topics into a day-by-day study schedule.

## The Problem
I usually have a few exams close together and end up cramming whatever comes first, running out of time for the topics I actually need to work on. I wanted something that tells me what to study each day so every topic gets covered before the test.

## How It Works
You add each exam with its date and topics. The program saves everything to `exams.json`. When you ask for a plan, it takes the topics you haven't finished, gives harder topics extra review sessions, and spreads them evenly across the days left before each exam. When you finish a topic, you mark it done and it drops out of the plan.

The code is split into three files:
- `src/planner.py` reads the command you typed and runs it
- `src/storage.py` loads and saves `exams.json`
- `src/scheduler.py` decides which day each topic goes on

![System Diagram](docs/system-diagram.png)

## Tech Stack
- **Language:** Python 3
- **Libraries:** `argparse`, `datetime`, `json`, `pathlib`, `unittest` (all built in), and `tabulate` for tables
- **Data storage:** a local JSON file, `exams.json`, created automatically
- **Data sources:** none, all data is typed in by the user
- **Tools:** Cursor, Git, GitHub

## Setup
1. Clone the repo and go into it:
   ```bash
   git clone https://github.com/Tvenk16/study-planner.git
   cd study-planner
   ```
2. Create a virtual environment and install the one dependency:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Run it:
   ```bash
   python3 src/planner.py --help
   ```

## Usage
| Command | What it does |
| --- | --- |
| `add "NAME" YYYY-MM-DD "Topic1,Topic2:3"` | Add an exam. `:1` to `:3` sets difficulty (default 1) |
| `countdown` | Days left for each exam, soonest first |
| `plan` | Day-by-day schedule for all exams |
| `done "NAME" "Topic"` | Mark a topic as studied |

### Example
```bash
python3 src/planner.py add "CS 180 Midterm" 2026-12-08 "Classes:3,Interfaces:2,Exceptions"
python3 src/planner.py plan
```
Output:
```
Date        Exam            Topic
----------  --------------  ----------
2026-11-29  CS 180 Midterm  Classes
2026-11-30  CS 180 Midterm  Interfaces
2026-12-02  CS 180 Midterm  Exceptions
2026-12-03  CS 180 Midterm  Classes
2026-12-05  CS 180 Midterm  Interfaces
2026-12-06  CS 180 Midterm  Classes
```

### Running the tests
```bash
python3 -m unittest discover tests -v
```

## Roadmap
- [x] Add an exam with a name, date, and topics
- [x] Make a day by day study schedule
- [x] Show how many days are left until each exam
- [x] Check off topics I've already studied
- [x] Save everything to a file so it's still there next time
- [x] Give harder topics more study days
- [ ] Set a max number of study hours per day
- [ ] Edit or delete an exam
- [ ] Spread out the work when two exams are close together

## Design
- [Eisenhower Matrix](docs/eisenhower-matrix.pdf)
- [Diagram Source File](docs/diagram-source-file.vsdx)

## Demo
[Video walkthrough](https://www.youtube.com/watch?v=4DQB75gd9D8)