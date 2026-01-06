# Timetable Generator

Generate conflict-free academic schedules with a point-and-click desktop experience powered by PyQt5 and a genetic algorithm back end.

## Feature Highlights

- Constraint-aware schedule builder that balances classes, labs, rooms, and instructors.
- Genetic Algorithm (GA) core in `components/GeneticAlgorithm.py` keeps search fast for large scenarios.
- Built-in resource editors for instructors, rooms, subjects, and sections.
- Import/export helpers plus sample `.gas` scenarios for quick experimentation.
- Custom lunch-break and time-slot settings via JSON configuration.

## Project Layout

```
TIMETABLE_DBMS/
├─ main.py                 # Application entry point
├─ components/             # GA, database, utilities, and core models
├─ containers/             # PyQt5 containers/views for each screen
├─ py_ui/ / qt_ui/         # Generated UI stubs and Qt Designer files
├─ gas_files/              # Ready-made GA scenario files and CSV data
├─ timeslots.json          # Default daily schedule definition
├─ style.qss               # Global stylesheet for the desktop app
└─ requirements.txt        # Python dependencies
```

## Prerequisites

- Python 3.10+ (virtual env recommended)
- Windows, macOS, or Linux with Qt runtime libraries
- Basic familiarity with PyQt5 apps and CSV editing for scenario data

## Quick Start

1. Create and activate a virtual environment:

```bash
python -m venv .venv
.\.venv\Scripts\activate      # Windows
source .venv/bin/activate      # macOS/Linux
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch the GUI:

```bash
python main.py
```

## Typical Workflow

1. Open the app and head to the resource tabs.
2. Add instructors with their availability windows.
3. Add rooms (lecture halls, labs) and capacity info.
4. Add subjects with required durations (1 hr classes, 2 hr labs by default).
5. Add sections/cohorts and link them to subjects.
6. Generate a solution from the Generate tab and iterate if needed.
7. Export or view the resulting timetable.

## Configuration Notes

- Lunch break: adjust via the GUI (`Timetable.set_lunch_break`) or edit `timeslots.json` to change default hours.
- Scenario data: update CSVs inside `gas_files/ama_scenarios/` or create new `.gas` bundles for custom campuses.
- Appearance: tweak `style.qss` for theming or swap out the Qt Designer files in `qt_ui/`.

## Troubleshooting

- **Missing Qt platform plugin**: ensure the virtual environment is active and reinstall PyQt5 (`pip install PyQt5 --force-reinstall`).
- **Slow generation**: trim the search space by reducing unused rooms/instructors or adjusting GA parameters in `components/GeneticAlgorithm.py`.
- **Schedule conflicts remain**: double-check resource availability windows and overlaps using the Resource Tracker module.

Feel free to open an issue or PR if you spot bugs or want to extend the optimizer.
