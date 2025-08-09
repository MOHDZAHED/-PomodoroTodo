# -PomodoroTodo
PomodoroTodo – A Complete Productivity Web Application built with Bolt.  🔹 What’s inside?  Pomodoro Timer ⏲ – Stay focused in structured intervals  Smart To-Do Manager 🗂 – Prioritize and track tasks effortlessly  Sleek, Responsive UI 💻 – Works seamlessly on any device  Performance Optimized 🚀 – Fast, lightweight, and reliable  .
PomodoroTodo – A Complete Productivity Web Application built with Bolt.

# Pomodoro- Productivity & Focus App

A beautiful, modern web application that seamlessly combines a to-do list with the Pomodoro time-management technique. Built with React, TypeScript, and Tailwind CSS.

## 🍅 Features

### Core Functionality
- **Smart Task Management**: Add, edit, delete, and reorder tasks with drag-and-drop
- **Pomodoro Timer**: Beautiful tomato-styled timer with automatic break transitions
- **Progress Tracking**: Visual dashboard with completion stats and charts
- **Local Storage**: All data persists automatically in your browser
- **Keyboard Shortcuts**: Efficient navigation with Space, N, and S keys

### User Experience
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **Smooth Animations**: Fade-in/out transitions for all interactions
- **Theme Support**: Choose from Tomato Red, Mint Green, or Midnight Dark
- **Sound Notifications**: Optional audio alerts for timer completion
- **Visual Progress**: Real-time circular progress indicators

### Accessibility
- **Keyboard Navigation**: Full keyboard support for all features
- **High Contrast**: Proper color contrast ratios for readability
- **Screen Reader Friendly**: Semantic HTML and ARIA attributes
- **Focus Management**: Clear focus states for all interactive elements

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

### Development
Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production
```bash
npm run build
```

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Start/Pause timer |
| `N` | Start timer with next incomplete task |
| `S` | Open settings |

## 🎨 Customization

### Timer Durations
- Work sessions: 1-120 minutes (default: 25)
- Break duration: 1-60 minutes (default: 5)
- Long break: 1-120 minutes (default: 15)

### Themes
- **Tomato Red**: Classic Pomodoro colors
- **Mint Green**: Calming productivity theme
- **Midnight Dark**: Professional dark accents

### Settings
- Auto-start break timer
- Sound notifications
- Custom durations for all timer types

## 🏗️ Architecture

### File Structure
```
src/
├── components/     # React components
├── context/        # Global state management
├── hooks/          # Custom React hooks
├── types/          # TypeScript interfaces
├── utils/          # Helper functions
└── styles/         # Global styles
```

### Key Components
- **AppContext**: Global state management with useReducer
- **TaskList**: Drag-and-drop task management
- **PomodoroTimer**: Circular timer with progress visualization
- **Dashboard**: Analytics and progress tracking
- **Settings**: Customization panel

### Data Persistence
All user data is automatically saved to localStorage:
- Tasks and completion status
- Timer settings and preferences
- Session history and statistics

## 🔧 Technical Details

### Built With
- **React 18** - Modern UI framework
- **TypeScript** - Type safety and better development experience
- **Tailwind CSS** - Utility-first CSS framework
- **@dnd-kit** - Accessible drag-and-drop functionality
- **Recharts** - Data visualization for progress tracking
- **React Hot Toast** - Elegant notifications

### Browser Support
- Chrome/Edge 88+
- Firefox 85+
- Safari 14+
- Mobile browsers with modern JavaScript support

## 📊 Data Tracking

The app tracks:
- Task completion rates
- Daily Pomodoro sessions
- Weekly progress trends
- Total focus time
- Productivity streaks

## 🎯 Productivity Tips

1. **Start Small**: Begin with 25-minute work sessions
2. **Take Breaks**: Honor the break periods for better focus
3. **Single Task**: Focus on one task per Pomodoro session
4. **Review Progress**: Check your dashboard for motivation
5. **Stay Consistent**: Use the app daily for habit formation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes with proper TypeScript types
4. Add tests if applicable
5. Submit a pull request

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🙏 Acknowledgments

- Inspired by Francesco Cirillo's Pomodoro Technique
- Icons from Lucide React
- Design inspiration from modern productivity apps
- Built with modern web standards and accessibility in mind
