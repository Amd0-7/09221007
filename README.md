# CS453 - Individual AI Project

## Student Information

- **Name:** Ahmed Aldeeb
- **Student ID:** 09221007
- **GitHub Username:** Amd0-7
- **Project:** Campus Delivery Agent
- **Course:** CS453 - Artificial Intelligence

## Project Description

The Campus Delivery Agent is an intelligent agent designed to deliver packages between locations inside a university campus.

The agent receives a starting location and a destination, observes the available paths, and uses search algorithms to find a valid route. After reaching the destination, it performs a service action to complete the delivery.

## Assigned Mission

The assigned variant is Variant 1, generated using the student ID.

| Parameter | Value |
|---|---|
| Start Location | S |
| Goal Location | F |
| Removed Edge | B-E |
| Heuristic | HEURISTICS['F'] |

## Required Tasks

- **Task 1:** Task description, PEAS and environment properties.
- **Task 2:** State representation, legal actions, transitions, goal test and costs.
- **Task 4:** Implement and test the agent simulator.
- **Task 5:** Implement Breadth-First Search (BFS).
- **Task 6:** Implement A* Search.
- **Task 10:** Sources, AI assistance disclosure and questions.
- **Task 11:** Submission checklist.

## Project Files

- `project.ipynb`: Main Jupyter Notebook containing the project explanations, Python code, search algorithms and execution results.
- `README.md`: Project description and instructions.
- `docs/`: Course guides and GitHub/Colab instructions.
- `references/`: Supplied course study materials.

## Requirements

- Python 3
- Google Colab
- Python standard library

No physical robot, website, GPU or paid API is required.

## How to Run

1. Open the project notebook in Google Colab.
2. Enter the student ID as text, preserving leading zeros.
3. Run the variant generation cell.
4. Run all notebook cells from top to bottom.
5. Check the simulator, BFS and A* results.
6. Verify that the agent reaches the goal and completes the delivery.

### Open Project in Google Colab

[Open project.ipynb in Google Colab](https://colab.research.google.com/github/Amd0-7/09221007/blob/master/project.ipynb)

## Search Algorithms

### Breadth-First Search (BFS)

BFS is an uninformed search algorithm. It explores locations level by level using a FIFO queue. Since all movements have equal cost, BFS finds a minimum-move path.

### A* Search

A* is an informed search algorithm that uses:

`f(n) = g(n) + h(n)`

- `g(n)`: Actual cost from the starting location.
- `h(n)`: Estimated remaining cost to the goal.
- `f(n)`: Estimated total path cost.

The supplied heuristic is admissible because it is based on the original graph before a road is removed.

## Expected Mission Results

- Start: S
- Goal: F
- Closed road: B-E
- Minimum movement cost: 3
- Expected final state: `(F, True)`
- Delivery completed: True

## Study References

- [Graph Search STUDENT Notebook](https://github.com/Amd0-7/09221007/blob/master/references/graph-search.ipynb)
- [Informed Search STUDENT Notebook](https://github.com/Amd0-7/09221007/blob/master/references/informed-search.ipynb)
- [Student Guide](https://github.com/Amd0-7/09221007/blob/master/docs/student-guide.pdf)
- [GitHub + Colab Instructions](https://github.com/Amd0-7/09221007/blob/master/docs/github-colab-guide.md)

The campus graph, variant helper and heuristic tables are supplied by the professor. The implementations and explanations are completed for this project.

## Sources and AI Assistance

The main source is the CS453 Two-Week Individual AI Project Workbook and the supplied course study references.

ChatGPT was used to help understand the requirements, develop and review Python code, and explain the algorithms. The notebook is executed and verified by the student, who is responsible for understanding and explaining the implementation.

## Repository and Submission

- **Repository:** https://github.com/Amd0-7/09221007
- **Visibility:** Public
- **Main Branch:** master
- **Main Notebook:** project.ipynb

The project will be submitted through Google Classroom using the repository URL and the final commit URL.
