# To-Do List Application

A modern, feature-rich to-do list application with local storage functionality. Organize your tasks, track progress, and manage your productivity all in one place.

## Features

✨ **Core Features**
- ✅ Add, edit, delete, and complete tasks
- 💾 Automatic local storage persistence
- 🔍 Filter tasks (All, Active, Completed)
- 📊 Real-time statistics (Total, Active, Completed counts)
- 🎨 Modern, responsive UI with gradient design
- 📱 Mobile-friendly interface

⚙️ **Advanced Features**
- 📤 Export tasks to JSON file
- 📥 Import tasks from JSON file
- ⌨️ Keyboard support (Enter to add tasks)
- 🎯 Clear all completed tasks at once
- 💡 Empty state message for motivation

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server or installation required!

### Usage

1. **Open the Application**
   - Open `index.html` in your web browser

2. **Add a Task**
   - Type your task in the input field
   - Click "Add Task" button or press Enter
   - Task appears at the top of the list

3. **Manage Tasks**
   - ✓ Check the checkbox to mark as completed
   - 🗑️ Click "Delete" to remove a task
   - Completed tasks show with strikethrough text

4. **Filter Tasks**
   - Click "All" to see all tasks
   - Click "Active" to see incomplete tasks
   - Click "Completed" to see finished tasks

5. **Statistics**
   - View real-time counts of Total, Active, and Completed tasks

6. **Export/Import**
   - **Export**: Click "Export" to download tasks as JSON file
   - **Import**: Click "Import" to load tasks from a JSON file

## Local Storage

Tasks are automatically saved to your browser's local storage. This means:
- ✅ Your tasks persist even after closing the browser
- ✅ Each browser/device has its own task list
- ⚠️ Clearing browser cache will delete stored tasks
- 💡 Export your tasks regularly for backup

## File Structure

```
├── index.html      # HTML structure and layout
├── styles.css      # Styling and animations
├── script.js       # JavaScript functionality and local storage
└── README.md       # Documentation
```

## Technical Details

### Local Storage Keys
- `todoApp_tasks` - Stores all tasks as JSON array

### Task Object Structure
```json
{
  "id": 1234567890,
  "text": "Task description",
  "completed": false,
  "createdAt": "7/3/2026, 10:30:45 AM"
}
```

### Browser Compatibility
- ✅ Chrome 4+
- ✅ Firefox 3.5+
- ✅ Safari 4+
- ✅ Edge (all versions)
- ✅ Opera 10.5+

## Tips & Tricks

1. **Backup Your Tasks**
   - Regularly export your tasks to keep a backup

2. **Clear Storage**
   - Your data is only stored locally in your browser
   - To clear all tasks, use browser developer tools or click "Clear Completed"

3. **Organize Tasks**
   - Add specific, actionable task descriptions
   - Use filtering to focus on what matters now

4. **Keyboard Shortcuts**
   - Press Enter while typing to quickly add a task

## Customization

### Change Colors
Edit the gradient in `styles.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Add More Features
The `TodoApp` class in `script.js` is well-structured for extensions:
- Add priority levels
- Add due dates
- Add categories/tags
- Add notes to tasks

## Troubleshooting

**Tasks not saving?**
- Check if local storage is enabled in your browser
- Clear browser cache and try again

**Import not working?**
- Ensure the JSON file has the correct task structure
- Try exporting a file first to see the proper format

**Performance issues?**
- Delete old completed tasks
- Export and clear storage, then import important tasks

## License

This project is open source and free to use.

## Author

Created with ❤️ for productivity enthusiasts

---

**Happy organizing! 🚀**
