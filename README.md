# My React Todo App

A feature-rich React todo list application built with modern React hooks and functional components.

## Features

- ✅ **Add new todos** - Quick input with Enter key support
- ✅ **Complete/Incomplete todos** - Click to toggle completion status
- ✅ **Delete todos** - Remove unwanted todos
- ✅ **Local Storage Persistence** - Todos are saved automatically and persist between sessions
- ✅ **Filtering** - View All, Active, or Completed todos
- ✅ **Inline Editing** - Double-click or use Edit button to modify todos
- ✅ **Clear Completed** - Remove all completed todos at once
- ✅ **Keyboard Navigation** - Enter to add, Escape to cancel editing
- ✅ **Responsive Design** - Clean, modern interface that works on all devices
- ✅ **Todo Counts** - See counts for each filter category

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone or download this project
2. Navigate to the project directory:
   ```bash
   cd my-react-todo-app
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application

#### Development Mode

Start the development server:
```bash
npm start
```

The app will open in your browser at [http://localhost:3000](http://localhost:3000).

#### Production Build

Create a production build:
```bash
npm run build
```

Serve the build:
```bash
npm install -g serve
serve -s build
```

### Testing

Run the test suite:
```bash
npm test
```

## Project Structure

```
my-react-todo-app/
├── public/
│   └── index.html
├── src/
│   ├── App.js          # Main application component
│   ├── App.css         # Application styles
│   ├── TodoItem.js     # Individual todo item component
│   ├── index.js        # Application entry point
│   └── index.css       # Global styles
├── package.json
└── README.md
```

## Usage

### Basic Operations

1. **Adding a Todo**: Type your todo in the input field and press Enter or click the "Add" button
2. **Completing a Todo**: Click on the todo text to toggle completion status
3. **Deleting a Todo**: Click the "Delete" button next to any todo

### Advanced Features

4. **Editing Todos**: 
   - Double-click on any active todo text to edit inline
   - Or click the "Edit" button next to any active todo
   - Press Enter to save changes or Escape to cancel
   - Click outside the input field to save

5. **Filtering Todos**:
   - **All**: Shows all todos (default)
   - **Active**: Shows only incomplete todos
   - **Completed**: Shows only completed todos
   - Each filter shows the count of todos in that category

6. **Managing Completed Todos**:
   - Use the "Clear Completed" button to remove all completed todos at once
   - Completed todos cannot be edited

7. **Data Persistence**:
   - Todos are automatically saved to your browser's local storage
   - Your todos will persist even after closing and reopening the browser

## Technologies Used

- React 18 with Hooks (useState, useEffect)
- CSS3 for modern, responsive styling
- Local Storage API for data persistence
- Create React App for development tooling

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - **Note: this is a one-way operation!**

## Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add some AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with Create React App
- React documentation and community
- Inspired by modern todo applications