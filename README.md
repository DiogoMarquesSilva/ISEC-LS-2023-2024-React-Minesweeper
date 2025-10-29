# ISEC - Scripting Languages (LS) - Minesweeper Game in React (2023/2024)

## Context

This repository contains the project materials developed for the practical assignment of the **Scripting Languages (LS)** course unit, part of the Computer Engineering degree at the Coimbra Institute of Engineering (ISEC), during the 2023/2024 academic year.

## Project Goal

The primary objective was to develop a functional **Minesweeper game** application using **React JS**, applying the concepts learned during the course. This involved demonstrating proficiency in React, JavaScript, HTML, and CSS.

## Key Aspects Covered

* **React Functional Components:** The application was structured using functional components, including `LevelPage` (difficulty selection), `GamePage` (main game interface), `Cell` (individual grid cell), `Timer`, and `GameStatus` (game outcome display).
* **State Management (`useState`):** Extensive use of the `useState` hook to manage game state, including selected difficulty level (`selectedLevel`), game status (`gameStatus`: playing, stopped, won, lost), mine count (`bombCount`), flag count (`flagCount`), cell properties (`celulas`, `matriz`), revealed cell count (`flippedCount`), and individual cell states (`rightClickState`, `flipped`).
* **Core Game Logic:**
    * **Difficulty Levels:** Implementation of three levels (Basic 9x9/10 mines, Medium 16x16/40 mines, Hard 30x16/99 mines) affecting grid size and mine count.
    * **Random Mine Placement:** Algorithm to randomly distribute mines across the board.
    * **Adjacent Mine Count:** Calculation and display of the number of adjacent mines for revealed cells.
    * **Cell Revealing:** Implementation of left-click logic, including the recursive revealing of adjacent empty cells (option 2).
    * **Flagging/Marking:** Implementation of right-click logic to cycle through cell states (normal, flagged as mine, marked as possible mine).
    * **Game End Detection:** Logic to identify win (all non-mine cells revealed) or loss (mine revealed) conditions.
    * **Restart Functionality:** Allowing the user to play again.
* **Interface Development:** Creation of a visually consistent and user-friendly interface using JavaScript, HTML, and CSS.

## Tools and Languages Used

* **Framework/Library:** React JS (v18)
* **Languages:** JavaScript, HTML, CSS
* **IDE:** Visual Studio Code (VS Code)

## Repository Contents

| File / Folder                     | Description                                                                                                |
| :-------------------------------- | :--------------------------------------------------------------------------------------------------------- |
| **`/Source/minesweeper-game-react/`** | **Contains the complete React project source code** (including `src`, `public`, `.gitignore`, `package.json`). |
| `Relatório TP LS.pdf`             | The final project report detailing the implementation and component structure.                  |
| `20232024_Trabalho Pratico_LS.pdf`  | The original assignment brief (Enunciado) for the course unit.                             |

## Authors

* Diogo Silva
* João Pomar
* Paulo Soares
