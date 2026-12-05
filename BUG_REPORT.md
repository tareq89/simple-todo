# Bug Report

## 1. Title
Editing a todo item allows empty task names.

## 2. Description
When editing an existing todo item, the application allows the user to save an empty task name. This results in a blank task appearing in the todo list.

## 3. Steps to Reproduce
1. Open the application in a web browser.
2. Add a new todo item (e.g., "Buy milk").
3. Click the Edit button.
4. Delete all text from the prompt.
5. Click OK.

## 4. Expected Result
The application should prevent saving an empty todo item.

## 5. Actual Result
The application saves an empty todo item and displays a blank entry in the list.

## 6. Proposed Solution
Add a validation condition to the `editTodo()` function to check whether the entered text is not empty or whitespace.

## 7. Fix Applied
Updated the condition:

`if (newText !== null && newText.trim() !== "")`

## 8. Testing
- Editing a todo item with valid text — Passed.
- Saving an empty todo item — Prevented.
- Deleting a todo item — Passed.

## 9. Status
Fixed and tested.