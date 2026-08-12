# To-Do List Application

A modern, feature-rich to-do list application with local storage functionality.

## Features

✅ **Add Tasks** - Easily add new tasks to your list  
✅ **Mark Complete** - Check off completed tasks  
✅ **Delete Tasks** - Remove individual tasks  
✅ **Filter Options** - View All, Active, or Completed tasks  
✅ **Local Storage** - Your tasks persist even after closing the browser  
✅ **Responsive Design** - Works perfectly on desktop and mobile  
✅ **Task Counter** - See how many tasks remain  
✅ **Clear Completed** - Bulk delete all completed tasks  

## How to Use

1. **Open** `index.html` in your web browser
2. **Add a task** by typing in the input field and clicking "Add Task" or pressing Enter
3. **Complete a task** by checking the checkbox
4. **Delete a task** by clicking the "Delete" button
5. **Filter tasks** using the All, Active, and Completed buttons
6. **Clear completed tasks** by clicking the "Clear Completed" button

## Technical Details

### Technologies Used
- **HTML5** - Structure
- **CSS3** - Styling with animations and gradients
- **Vanilla JavaScript** - Functionality
- **LocalStorage API** - Data persistence

### Data Structure
Each todo item is stored with:
```javascript
{
  id: timestamp,
  text: "Task description",
  completed: boolean,
  createdAt: "Date string"
}
```

### LocalStorage
All todos are automatically saved to the browser's localStorage under the key `todos`. This means:
- Tasks persist between browser sessions
- No backend/server required
- Works completely offline
- Data is only stored locally (not synced across devices)

## Browser Support
- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Opera (Latest)

## Tips
- Use the filter buttons to focus on active or completed tasks
- Press Enter to quickly add a task without clicking the button
- Your data is saved automatically - no need to manually save
- Clear your browser's cache to reset all tasks

## Future Enhancements
- Due dates and reminders
- Task categories/tags
- Dark mode
- Cloud sync
- Export/Import functionality
