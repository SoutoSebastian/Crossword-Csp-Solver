# Crossword Solver using CSP

This project implements a crossword puzzle solver by modeling the problem as a
**Constraint Satisfaction Problem (CSP)**.

The solver uses classical AI techniques such as backtracking search,
arc consistency, and heuristics to efficiently find a valid assignment of
words to the crossword grid.

---

## 🧠 Techniques Used

- Constraint Satisfaction Problems (CSP)
- Backtracking Search
- Arc Consistency (AC-3)
- Node Consistency
- Heuristics:
  - Minimum Remaining Values (MRV)
  - Degree Heuristic
  - Least Constraining Value (LCV)

---

## 📁 Project Structure

- `crossword.py`: Defines the crossword structure, variables, and overlaps.
- `generate.py`: CSP solver implementation and program entry point.
- `data/`: Crossword structures and word lists.
- `assets/`: Fonts used for image generation.

---

## ▶️ How to Run

From the project root directory:

```bash
python generate.py data/structure1.txt data/words1.txt output.png
```

## 🖼️ Example Output

██████████████
███████M████N█
█INTELLIGENCE█
█N█████N████T█
█F██LOGIC███W█
█E█████M████O█
█R███REASON█R█
███████X████K█
██████████████

An image file can also be generated using the optional output argument.

## 📌 Notes

- Words are not reused across the crossword.

- All constraints are enforced incrementally to reduce the search space.

- This project was developed as part of an Artificial Intelligence course on Edutin.