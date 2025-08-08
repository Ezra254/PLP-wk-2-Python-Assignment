# List Operations Script

## Overview
This Python script demonstrates basic list operations including creating a list, appending elements, inserting an element at a specific position, extending the list with another list, removing an element, sorting the list, and finding the index of a specific value.

## Code Description
The script performs the following operations on a list called `my_list`:
1. Creates an empty list.
2. Appends the values `10`, `20`, `30`, and `40` to the list.
3. Inserts the value `15` at the second position (index 1).
4. Extends the list with another list containing `50`, `60`, and `70`.
5. Removes the last element from the list.
6. Sorts the list in ascending order.
7. Finds and prints the index of the value `30`.
8. Prints the final sorted list.

## Expected Output
Running the script will produce the following output:
```
3
[10, 15, 20, 30, 40, 50, 60]
```

- `3` is the index of the value `30` in the sorted list.
- The final list `[10, 15, 20, 30, 40, 50, 60]` shows the result after all operations.

## How to Run
1. Ensure you have Python installed (version 3.x recommended).
2. Save the script as a `.py` file (e.g., `list_operations.py`).
3. Run the script using a Python interpreter:
   ```bash
   python list_operations.py
   ```

## Requirements
- Python 3.x
- No additional libraries are required.

## Notes
- The script uses basic Python list methods: `append()`, `insert()`, `extend()`, `pop()`, `sort()`, and `index()`.
- The operations are performed sequentially, and each step modifies the list accordingly.