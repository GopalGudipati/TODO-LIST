# Simple Todo List

A small browser-based todo list built with plain HTML, CSS, and JavaScript. It runs without a backend or build tools and stores items in the current browser using `localStorage`.

## Features

- Add a task with the **Add** button or Enter.
- Mark tasks complete with a checkbox.
- Double-click a task's text to edit it.
- Delete a task.
- Keep the list after refreshing the page in the same browser.

## Run it

Clone the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/GopalGudipati/TODO-LIST.git
cd TODO-LIST
```

Then open `index.html` from your file manager. No server, package installation, or API keys are required.

## How storage works

Tasks are saved in browser `localStorage` under the `todos` key. Data stays in that browser profile on that device; it is not synchronized to an account or another device. Clearing browser storage removes the saved tasks.

## Project files

```text
index.html       Page markup and task controls
css/style.css    Layout and styling
js/script.js     Task actions and local persistence
```

## Technology

- HTML5
- CSS
- Vanilla JavaScript
- Browser `localStorage`

This is a small learning project. It has no login, cloud sync, due-date scheduling, or shared task list.
