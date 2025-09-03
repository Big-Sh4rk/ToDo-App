# Todo App

A modern, feature-rich todo list application built with React 18, TypeScript, and Tailwind CSS. Includes filtering, persistence, and a clean user interface.

## 🎯 Project Overview

This project builds upon basic React concepts and introduces array manipulation, filtering, local storage persistence, and more complex state management. You'll create a fully functional todo application with modern UX patterns.

## ✨ Features

- Add new todos with validation
- Mark todos as completed/incomplete
- Delete individual todos
- Filter todos (All, Active, Completed)
- Clear all completed todos
- Persist data in localStorage
- Task counter and statistics
- Responsive design
- Drag and drop reordering (advanced)

## 🛠 Tech Stack

- **Frontend**: React 18, TypeScript
- **Styling**: Tailwind CSS
- **Build Tool**: Bun
- **Storage**: localStorage
- **Icons**: Lucide React (optional)

## 📋 Prerequisites

- Node.js 20v
- Bun (latest version)
- Understanding of React hooks and TypeScript

## 🚀 Getting Started

### 1. Create the project

```bash
# Create new React project with TypeScript
bun create react-app todo-app --template typescript
cd todo-app
```

### 2. Install dependencies

```bash
# Install Tailwind CSS
bun add -D tailwindcss postcss autoprefixer
bun dlx tailwindcss init -p

# Install optional dependencies
bun add lucide-react uuid
bun add -D @types/uuid
```

### 3. Configure Tailwind CSS

Update `tailwind.config.js`:
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        todo: {
          bg: '#f8fafc',
          card: '#ffffff',
          primary: '#3b82f6',
          secondary: '#64748b',
          success: '#10b981',
          danger: '#ef4444'
        }
      }
    },
  },
  plugins: [],
}
```

### 4. Setup Tailwind in CSS

Add to `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .todo-input {
    @apply w-full px-4 py-3 text-lg border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent;
  }
  
  .todo-item {
    @apply flex items-center gap-3 p-4 bg-white rounded-lg shadow-sm border border-gray-100 transition-all duration-200 hover:shadow-md;
  }
}
```

### 5. Run the development server

```bash
bun dev
```

Application available at `http://localhost:3000`

## 🏗 Project Structure

```
todo-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── TodoApp.tsx
│   │   ├── TodoInput.tsx
│   │   ├── TodoItem.tsx
│   │   ├── TodoList.tsx
│   │   ├── TodoFilters.tsx
│   │   └── TodoStats.tsx
│   ├── hooks/
│   │   ├── useTodos.ts
│   │   └── useLocalStorage.ts
│   ├── types/
│   │   └── todo.ts
│   ├── utils/
│   │   ├── storage.ts
│   │   └── todoHelpers.ts
│   ├── constants/
│   │   └── filters.ts
│   ├── App.tsx
│   ├── index.tsx
│   └── index.css
├── package.json
├── tsconfig.json
└── tailwind.config.js
```

## 🎯 Learning Objectives

- **Array State Management**: Add, remove, and update items in arrays
- **Filtering & Searching**: Implement multiple filter options
- **Local Storage**: Persist data between browser sessions
- **Complex State**: Manage multiple related state values
- **TypeScript Interfaces**: Define complex data structures
- **Component Communication**: Pass data between parent and child components
- **Performance**: Optimize re-renders with proper key props

## 📝 Implementation Checklist

### Core Features
- [ ] Todo interface with id, text, completed, and createdAt
- [ ] Add new todos with input validation
- [ ] Toggle todo completion status
- [ ] Delete individual todos
- [ ] Display todo count

### Filtering System
- [ ] Show all todos
- [ ] Filter active (incomplete) todos
- [ ] Filter completed todos
- [ ] Clear all completed functionality
- [ ] Active filter state management

### Data Persistence
- [ ] Save todos to localStorage
- [ ] Load todos on app initialization
- [ ] Update localStorage on every change
- [ ] Handle localStorage errors gracefully

### Advanced Features
- [ ] Edit todo text inline
- [ ] Mark all as complete/incomplete
- [ ] Search/filter by text
- [ ] Todo statistics (total, completed, remaining)
- [ ] Drag and drop reordering
- [ ] Keyboard shortcuts (Enter to add, Escape to cancel)

### UI/UX Enhancements
- [ ] Loading states
- [ ] Empty state when no todos
- [ ] Smooth animations and transitions
- [ ] Responsive design
- [ ] Accessibility features (ARIA labels, focus management)

## 🧪 Testing Scenarios

1. **Basic CRUD**: Add, complete, delete todos
2. **Filtering**: Test all filter options
3. **Persistence**: Refresh browser, check data persists
4. **Edge Cases**: Empty input, very long todo text
5. **Bulk Operations**: Mark all complete, clear completed
6. **Responsive**: Test on mobile devices

## 🎨 Design Guidelines

- Clean, minimal interface inspired by modern todo apps
- Clear visual distinction between completed and active todos
- Intuitive iconography and button placement
- Smooth hover and focus states
- Mobile-first responsive design
- Consistent spacing and typography

## 📚 Key Concepts Covered

- **useState** with complex objects and arrays
- **useEffect** for side effects (localStorage)
- **Custom Hooks** for reusable logic
- **TypeScript Interfaces** for data modeling
- **Array Methods**: map, filter, reduce, find
- **Local Storage API** integration
- **Component Composition** patterns
- **Event Handling** with proper typing

## 🔧 Commands

```bash
# Development
bun dev

# Build for production
bun run build

# Preview production build
bun run preview

# Type checking
bun run tsc --noEmit

# Format code (if prettier configured)
bun run format
```

## 💡 Pro Tips

1. **Use unique IDs**: Generate UUIDs for todo items
2. **Optimize renders**: Use React.memo for TodoItem components
3. **Error boundaries**: Handle localStorage quota exceeded
4. **Keyboard accessibility**: Support Enter, Escape, and Tab navigation
5. **Debounce search**: If implementing search functionality

## 🌟 Extension Ideas

After completing the core features, consider adding:

- Categories/tags for todos
- Due dates and reminders
- Priority levels
- Bulk edit functionality
- Export/import todos
- Dark mode toggle
- Todo templates
- Collaboration features

## 🚀 Deployment

Deploy your todo app to:
- Vercel: `bun add -g vercel && vercel`
- Netlify: Drag and drop build folder
- GitHub Pages: Use GitHub Actions

Happy coding! ✅