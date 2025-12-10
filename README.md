Redux Toolkit Todo App
A simple and optimized Todo application built with React, Redux Toolkit, and Tailwind CSS. This app allows users to add, edit, and remove todos with a clean, responsive UI.

Features
Add Todos: Create new todo items with validation to prevent empty entries.
Edit Todos: Inline editing of existing todos with save/cancel options.
Remove Todos: Delete individual todos with a confirmation-free action.
Responsive Design: Styled with Tailwind CSS for a modern, dark-themed interface.
Performance Optimized: Uses React.memo, useMemo, and useCallback for efficient rendering.
Accessibility: Includes ARIA labels, semantic HTML, and keyboard navigation support.
Error Handling: Basic error boundary to catch and display app errors gracefully.
Technologies Used
React: For building the user interface.
Redux Toolkit: For state management with slices, actions, and reducers.
Tailwind CSS: For utility-first styling.
Vite: Assumed as the build tool (based on .jsx files), but adaptable to Create React App.
JavaScript/ES6+: Core language features.
Installation
Clone the repository:

bash

Copy code
git clone https://github.com/sheeraz-H/reduxToolkitTodo.git
cd reduxToolkitTodo
Install dependencies:

bash

Copy code
npm install
Start the development server:

bash

Copy code
npm run dev
Open your browser and navigate to http://localhost:3000 (or the port specified by Vite).

Usage
Adding a Todo: Type in the input field and click "Add Todo" or press Enter.
Editing a Todo: Click the edit icon (pencil) next to a todo, modify the text, and click "Save" or "Cancel".
Removing a Todo: Click the delete icon (trash) next to a todo to remove it.
The app persists todos in memory (via Redux state). Refreshing the page will reset to the initial state.
Project Structure

Copy code
reduxToolkitTodo/
├── public/
│   └── index.html          # Main HTML file
├── src/
│   ├── app/
│   │   └── store.js        # Redux store configuration
│   ├── features/
│   │   └── todo/
│   │       └── todoSlice.js # Todo slice with reducers and actions
│   ├── components/
│   │   ├── AddTodo.jsx     # Component for adding new todos
│   │   └── Todos.jsx       # Component for displaying and managing todos
│   ├── App.jsx             # Main app component
│   ├── App.css             # Global styles with Tailwind imports
│   ├── index.css           # Additional global styles (if any)
│   └── main.jsx            # App entry point with ReactDOM render
├── package.json            # Dependencies and scripts
├── tailwind.config.js      # Tailwind CSS configuration
├── vite.config.js          # Vite configuration (if using Vite)
└── README.md               # This file
Key Optimizations
State Management: Redux Toolkit ensures immutable updates and efficient re-renders.
Component Memoization: React.memo and useMemo prevent unnecessary re-renders.
Validation: Input trimming and checks prevent invalid todos.
UI/UX: Dark theme, hover effects, and disabled states for better interaction.
Development Aids: React.StrictMode and ErrorBoundary for debugging and error handling.
Contributing
Feel free to fork the repository and submit pull requests. For major changes, please open an issue first to discuss what you'd like to change.
