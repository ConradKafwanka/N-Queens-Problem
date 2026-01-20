# N-Queens Problem

## Description

This Python script implements a solution to the classic N-Queens problem using backtracking. The N-Queens problem involves placing N queens on an N x N chessboard such that no two queens can attack each other. Queens attack along the same row, column, or diagonal.

The script represents the chessboard as a 2D array (list of lists) where 0 indicates an empty square and 1 indicates a queen. It uses backtracking to place queens row by row, ensuring each placement is safe before proceeding.

## Features

- **Backtracking Algorithm**: Efficiently explores possible queen placements and backtracks when a dead end is reached.
- **Safety Checks**: Verifies that no queen is under attack by checking columns and diagonals.
- **Solution Output**: Prints the solved board with queens marked as 1s.
- **Configurable N**: Easily change the value of N to solve for different board sizes.

## Requirements

- Python 3.x (no external libraries required)

## How to Run

1. Ensure Python 3.x is installed on your system.
2. Navigate to the directory containing `N-Queens Problem.py`.
3. Run the script using the command:
   ```
   python "N-Queens Problem.py"
   ```
4. The script will solve for N=8 by default and display the solution if found.

To solve for a different N, modify the `n = 8` line in the script to your desired value.

## Code Overview

- **`is_safe(board, row, col, n)`**: Checks if placing a queen at the given position is safe by examining the column and diagonals in previous rows.
- **`solve_n_queens(board, row, n)`**: Recursive function that attempts to place queens row by row using backtracking.
- **`print_board(board, n)`**: Prints the chessboard to the console.
- **`n_queens(n)`**: Initializes the board and starts the solving process.

## Example Output

For N=8, the script might output:
```
Solution found:
1 0 0 0 0 0 0 0
0 0 0 0 1 0 0 0
0 0 0 0 0 0 0 1
0 0 0 0 0 1 0 0
0 0 1 0 0 0 0 0
0 0 0 0 0 0 1 0
0 1 0 0 0 0 0 0
0 0 0 1 0 0 0 0
```

## Notes

- This implementation finds one valid solution. For finding all solutions, the code would need modification.
- The algorithm is efficient for small N (e.g., up to 20) but may be slow for larger values due to the exponential nature of backtracking.</content>