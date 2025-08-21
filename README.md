# User Profiles App

A clean, performant React web application that displays user profiles with real-time search functionality.

## Features

- **User Profiles Display**: Shows five hardcoded user profiles with avatars, names, and email addresses
- **Real-time Search**: Instant filtering of users by first name, last name, or full name
- **Modern Design**: Clean, responsive UI with smooth animations and hover effects
- **Performance Optimized**: Uses React hooks like `useMemo` for efficient filtering
- **Mobile Responsive**: Works seamlessly on desktop, tablet, and mobile devices

## User Profiles

The app includes five sample users:
- Sarah Johnson
- Michael Chen  
- Emily Rodriguez
- David Thompson
- Lisa Williams

Each profile includes:
- Professional avatar (from Unsplash)
- First and last name
- Email address

## Search Functionality

- **Real-time filtering**: Results update as you type
- **Case-insensitive search**: Works regardless of capitalization
- **Multiple search criteria**: Search by first name, last name, or full name
- **Clear search**: Easy-to-use clear button when search has results
- **No results handling**: Helpful message when no matches are found

## Technology Stack

- **React 18** with TypeScript
- **CSS3** with modern features (Grid, Flexbox, CSS Variables)
- **Responsive Design** with mobile-first approach
- **Performance Optimizations** with React hooks

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone or download the project
2. Navigate to the project directory:
   ```bash
   cd user-profiles-app
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view it in the browser

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (one-way operation)

## Project Structure

```
src/
├── components/
│   ├── SearchBar.tsx      # Search input component
│   ├── SearchBar.css      # Search bar styles
│   ├── UserCard.tsx       # Individual user profile card
│   └── UserCard.css       # User card styles
├── data/
│   └── users.ts           # User data and TypeScript interfaces
├── App.tsx                # Main application component
├── App.css                # Global styles and layout
└── index.tsx              # Application entry point
```

## Design Features

- **Gradient Background**: Beautiful purple gradient background
- **Glass Morphism**: Semi-transparent container with backdrop blur
- **Smooth Animations**: Hover effects and transitions throughout
- **Modern Typography**: Clean, readable font stack
- **Consistent Spacing**: Well-organized layout with proper spacing
- **Accessibility**: Proper ARIA labels and keyboard navigation

## Performance Features

- **Memoized Filtering**: Uses `useMemo` to prevent unnecessary re-computations
- **Optimized Images**: Avatar images are optimized and cached
- **Efficient Rendering**: Only re-renders when search term changes
- **CSS Optimizations**: Hardware-accelerated animations and transitions

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Local Development vs Web-based GenAI Sandbox

This application demonstrates the advantages of local development:

**Local Development Benefits:**
- ✅ Full control over the development environment
- ✅ Access to all npm packages and dependencies
- ✅ Real-time hot reloading
- ✅ Complete debugging capabilities
- ✅ Custom build configurations
- ✅ Version control integration
- ✅ Performance profiling tools
- ✅ Custom domain and hosting options

**Web-based GenAI Sandbox Limitations:**
- ❌ Limited package availability
- ❌ Restricted file system access
- ❌ No persistent development environment
- ❌ Limited debugging capabilities
- ❌ No custom build processes
- ❌ Restricted network access
- ❌ Limited performance optimization options

## Future Enhancements

Potential improvements for the application:
- Add user profile editing capabilities
- Implement sorting options (by name, email, etc.)
- Add pagination for larger user lists
- Include user details modal/page
- Add dark mode toggle
- Implement user favorites/bookmarks
- Add export functionality (CSV, JSON)
- Include user statistics and analytics

## License

This project is open source and available under the [MIT License](LICENSE).
# user-profiles-app
