# Smart Task Management System

A simple, beginner-friendly task management application built using a single HTML file.

## Features

- Add a new task
- View all tasks
- Edit an existing task
- Delete a task
- Mark tasks as Completed/Pending
- Search tasks
- Filter by status
- Filter by priority
- Store data using browser LocalStorage
- Due dates
- Task priority: Low, Medium, High
- Categories
- Dashboard with task statistics
- Smart Task Assistant
- Dark mode
- Responsive design

## Technology

- HTML
- CSS
- JavaScript
- Browser LocalStorage

## Project Structure

```text
smart-task-management-system/
│
├── index.html
├── README.md
├── ARCHITECTURE.md
└── screenshots/
    └── .gitkeep
```

## How to Run

No installation is required.

1. Open `index.html` in Chrome, Edge, or another modern browser.
2. Add tasks using the Add New Task section.
3. Use the task actions to complete, edit, or delete tasks.
4. Use Search and Filters to find tasks.
5. Use the Smart Task Assistant for task prioritization suggestions.

## Data Storage

Task data is stored in the browser using LocalStorage. This means the application works without a backend or external database.

## Smart Task Assistant

The assistant analyzes:
- overdue tasks
- high-priority pending tasks
- tasks due today
- categories containing the most pending work

It then generates simple task-prioritization suggestions.

## Deployment

Because the project is a static HTML application, it can be deployed using GitHub Pages.

Example project URL:

`https://YOUR-USERNAME.github.io/smart-task-management-system/`

## References

1. GitHub Documentation – Creating a Repository
   https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github

2. GitHub Documentation – Uploading a Project
   https://docs.github.com/en/get-started/start-your-journey/uploading-a-project-to-github

3. MDN – Web Storage API
   https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API

4. MDN – Using the Web Storage API
   https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API

5. GitHub Pages Documentation
   https://docs.github.com/en/pages/getting-started-with-github-pages

## Assessment Deliverables

- GitHub repository containing source code
- README
- Architecture diagram
- Application screenshots
- Optional deployed application link
- 10-minute project demonstration
