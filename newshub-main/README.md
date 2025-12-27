# 📱 News Aggregator - Frontend (React/MERN)

A modern, responsive React-based frontend application for the News Aggregator platform. Provides an intuitive user interface for browsing news, searching articles, and accessing personalized recommendations.

## 🎯 Project Overview

This frontend application is built with React 19 and Vite, featuring a modern UI with Tailwind CSS. It connects to the Java backend via RESTful APIs to display news articles, provide search functionality, and deliver personalized user experiences.

---

## ✨ Key Features

### 🏠 Home Page
- **Featured News Carousel**: Hero section with top stories
- **Category Sections**: Organized news by category (World, Politics, Tech, Sports)
- **Trending Articles**: Horizontal scrollable trending news
- **Editor's Picks**: Curated content sidebar
- **Most Read**: Popular articles tracking

### 📰 All News Page
- **Comprehensive News Listing**: All articles with pagination
- **Advanced Search Bar**: Real-time search with autocomplete
- **Spell Check Integration**: "Did you mean?" suggestions
- **Category Filtering**: Modern horizontal tabs
- **Page Navigation**: Previous/Next buttons with page numbers
- **Responsive Cards**: Article cards with hover effects

### 🔍 Search Features
- **Autocomplete Suggestions**: Real-time search suggestions
- **Spell Checking**: Automatic typo correction
- **Search History**: Tracks user search patterns
- **Fuzzy Matching**: Finds similar terms

### 🎯 Personalized Recommendations
- **User-Based Recommendations**: Content based on reading history
- **Search History Integration**: Recommendations from search queries
- **Category-Specific**: Filtered by user preferences
- **Real-Time Updates**: Dynamic content refresh

### 👤 User Features
- **Authentication**: Secure login and registration
- **User Profile**: Personal dashboard
- **Reading History**: Track viewed articles
- **Saved Preferences**: Category and source preferences

### 🤖 AI Features
- **Article Summarization**: AI-powered summaries with modal
- **Text-to-Speech**: Audio playback for accessibility
- **Smart Recommendations**: ML-based content suggestions

---

## 🛠️ Technology Stack

### Core Technologies
- **React**: 19.1.1
- **Vite**: Latest (Rolldown build tool)
- **Node.js**: v18+
- **JavaScript**: ES6+

### State Management
- **Redux Toolkit**: 2.10.1
- **React Redux**: Latest
- **Redux Thunk**: Async actions

### Routing
- **React Router DOM**: 7.9.5
- **Protected Routes**: Authentication-based routing

### Styling
- **Tailwind CSS**: 4.1.17
- **PostCSS**: Latest
- **Autoprefixer**: Latest

### HTTP & API
- **Axios**: 1.13.2
- **REST API Integration**: Backend communication

### UI Components
- **Lucide React**: 0.554.0 (Icons)
- **Custom Components**: Reusable UI elements

---

## 📁 Project Structure

```
newshub/
├── public/                          # Static assets
│   ├── vite.svg
│   └── ...
├── src/
│   ├── main.jsx                     # Application entry point
│   ├── App.jsx                      # Main App component
│   ├── index.css                    # Global styles
│   ├── components/                  # React Components
│   │   ├── Home.jsx                 # Homepage with featured news
│   │   ├── AllNews.jsx              # All news with search & filters
│   │   ├── Navbar.jsx               # Navigation bar
│   │   ├── Recommendations.jsx      # Personalized recommendations
│   │   ├── SummarizeModal.jsx       # AI summarization modal
│   │   ├── Loader.jsx               # Loading spinner
│   │   ├── Toast.jsx                # Notification component
│   │   └── ProtectedRoute.jsx       # Route protection
│   ├── pages/                       # Page Components
│   │   ├── Login.jsx                # Login page
│   │   ├── Register.jsx             # Registration page
│   │   └── Profile.jsx              # User profile
│   ├── features/                    # Redux Slices
│   │   ├── auth/
│   │   │   └── authSlice.js         # Authentication state
│   │   ├── news/
│   │   │   ├── newsSlice.js         # News state
│   │   │   └── allNewsSlice.js      # All news state
│   │   ├── recommendation/
│   │   │   └── recommendationSlice.js  # Recommendation state
│   │   └── summarization/
│   │       └── summarizationSlice.js   # Summarization state
│   ├── app/
│   │   └── store.js                 # Redux store configuration
│   └── utils/
│       └── imageHelpers.js          # Utility functions
├── .gitignore
├── package.json                     # NPM dependencies
├── package-lock.json
├── vite.config.js                   # Vite configuration
├── tailwind.config.js               # Tailwind configuration
├── postcss.config.js                # PostCSS configuration
├── eslint.config.js                 # ESLint configuration
└── README.md                        # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js**: v18 or higher
- **npm**: v9 or higher
- **Backend**: Java backend running on `http://localhost:8080`

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd newshub
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables**

Create a `.env` file in the root directory:
```env
VITE_API_URL=http://localhost:8080
```

4. **Run development server**
```bash
npm run dev
```

The frontend will start on `http://localhost:5173`

---

## 📦 Available Scripts

### Development
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

---

## ⚙️ Configuration

### Vite Configuration (`vite.config.js`)

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
});
```

### Tailwind Configuration (`tailwind.config.js`)

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#667eea',
        secondary: '#764ba2',
      },
    },
  },
  plugins: [],
}
```

---

## 🎨 UI Components

### Home Component
**File**: `src/components/Home.jsx`

**Features**:
- Hero section with featured story
- Top stories list
- Trending news carousel
- Category sections (Politics, Technology)
- Sidebar with most read and editor's picks
- AI summarization integration
- Article click tracking

**State Management**:
```javascript
const { newsData, loading, error } = useSelector((state) => state.news);
const { user } = useSelector((state) => state.auth);
```

### AllNews Component
**File**: `src/components/AllNews.jsx`

**Features**:
- Search bar with autocomplete
- Spell check suggestions
- Category filter tabs
- Pagination controls
- Article cards with images
- Loading states
- Empty states

**Search Integration**:
```javascript
const handleSearch = (query) => {
  dispatch(fetchAllNews({ page: 1, size: 20, query, section }));
  dispatch(trackSearch({ userId: user.email, query }));
};
```

### Recommendations Component
**File**: `src/components/Recommendations.jsx`

**Features**:
- Personalized news feed
- Category filtering
- User interaction tracking
- Real-time updates
- Loading states

### SummarizeModal Component
**File**: `src/components/SummarizeModal.jsx`

**Features**:
- AI-powered summarization
- Loading states
- Error handling
- Copy to clipboard
- Responsive design

---

## 🔄 State Management (Redux)

### Store Configuration
**File**: `src/app/store.js`

```javascript
import { configureStore } from '@reduxjs/toolkit';
import authReducer from '../features/auth/authSlice';
import newsReducer from '../features/news/newsSlice';
import allNewsReducer from '../features/news/allNewsSlice';
import recommendationReducer from '../features/recommendation/recommendationSlice';
import summarizationReducer from '../features/summarization/summarizationSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer,
    news: newsReducer,
    allNews: allNewsReducer,
    recommendations: recommendationReducer,
    summarization: summarizationReducer,
  },
});
```

### Auth Slice
**File**: `src/features/auth/authSlice.js`

**State**:
```javascript
{
  user: null,
  token: null,
  isAuthenticated: false,
  loading: false,
  error: null
}
```

**Actions**:
- `login(credentials)`
- `register(userData)`
- `logout()`

### News Slice
**File**: `src/features/news/newsSlice.js`

**State**:
```javascript
{
  newsData: {
    topStories: [],
    trending: [],
    politics: [],
    techArticles: []
  },
  loading: false,
  error: null
}
```

**Actions**:
- `fetchNews()`
- `fetchNewsByCategory(category)`

### AllNews Slice
**File**: `src/features/news/allNewsSlice.js`

**State**:
```javascript
{
  items: [],
  currentPage: 1,
  totalPages: 0,
  loading: false,
  error: null
}
```

**Actions**:
- `fetchAllNews({ page, size, query, section })`
- `setPage(page)`

### Recommendation Slice
**File**: `src/features/recommendation/recommendationSlice.js`

**State**:
```javascript
{
  recommendations: [],
  loading: false,
  error: null
}
```

**Actions**:
- `fetchRecommendations(userId)`
- `trackArticleClick({ userId, articleId, section })`
- `trackSearch({ userId, query })`

---

## 🎨 Styling

### Tailwind CSS Classes

**Common Patterns**:
```css
/* Gradient backgrounds */
bg-gradient-to-br from-blue-50 via-white to-blue-50

/* Card styles */
bg-white rounded-3xl shadow-md hover:shadow-xl transition-all

/* Button styles */
bg-gradient-to-r from-blue-600 to-blue-700 text-white px-8 py-3 rounded-2xl

/* Text styles */
text-3xl font-bold text-blue-900
```

### Custom CSS
**File**: `src/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-thumb {
  background: #667eea;
  border-radius: 4px;
}

/* Smooth transitions */
* {
  transition-property: color, background-color, border-color, transform, box-shadow;
  transition-duration: 200ms;
  transition-timing-function: ease-in-out;
}
```

---

## 🔌 API Integration

### Axios Configuration

```javascript
import axios from 'axios';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8080';

export const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});
```

### API Endpoints Used

**News**:
- `GET /api/news?page={page}&size={size}`
- `GET /api/news/search?query={query}&page={page}&size={size}`
- `GET /api/news/category/{category}?page={page}&size={size}`

**Search**:
- `GET /api/search-suggest?query={query}&limit={limit}`
- `POST /api/spellcheck` - Body: `{ text: string }`
- `POST /api/search-increment` - Body: `{ userId, query }`

**Recommendations**:
- `GET /api/recommendations/{userId}?limit={limit}`
- `POST /api/recommendations/track` - Body: `{ userId, articleId, interactionType }`

**AI Features**:
- `POST /api/summarize` - Body: `{ text, maxLength }`
- `POST /api/text-to-speech` - Body: `{ text }`

**Authentication**:
- `POST /api/auth/register` - Body: `{ username, email, password }`
- `POST /api/auth/login` - Body: `{ email, password }`

---

## 📱 Responsive Design

### Breakpoints
```javascript
// Tailwind default breakpoints
sm: '640px'   // Mobile landscape
md: '768px'   // Tablet
lg: '1024px'  // Desktop
xl: '1280px'  // Large desktop
2xl: '1536px' // Extra large
```

### Mobile-First Approach
- Base styles for mobile
- `md:` prefix for tablet and up
- `lg:` prefix for desktop and up

---

## ♿ Accessibility

### Features Implemented
- **Semantic HTML**: Proper heading hierarchy
- **ARIA Labels**: Screen reader support
- **Keyboard Navigation**: Tab navigation support
- **Alt Text**: Images with descriptive alt text
- **Color Contrast**: WCAG AA compliant
- **Text-to-Speech**: Audio playback option

---

## 🎯 User Experience

### Loading States
- Skeleton loaders for content
- Spinner for actions
- Smooth transitions

### Error Handling
- User-friendly error messages
- Retry mechanisms
- Fallback UI

### Animations
- Fade-in effects
- Hover transformations
- Smooth page transitions
- Loading animations

---

## 🔐 Security

### Implemented Features
- **XSS Protection**: React's built-in sanitization
- **CORS**: Configured in backend
- **Authentication**: Token-based auth
- **Protected Routes**: Route guards
- **Input Validation**: Client-side validation

---

## 🧪 Testing

### Run Tests
```bash
npm run test
```

### Testing Libraries
- React Testing Library
- Jest
- Vitest

---

## 📊 Performance

### Optimizations
- **Code Splitting**: Route-based splitting
- **Lazy Loading**: Component lazy loading
- **Image Optimization**: Responsive images
- **Caching**: Redux state caching
- **Debouncing**: Search input debouncing

### Build Optimization
```bash
npm run build
```
- Minification
- Tree shaking
- Asset optimization

---

## 🐛 Troubleshooting

### Frontend build errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
rm -rf node_modules/.vite
```

### API connection issues
- Verify backend is running on `http://localhost:8080`
- Check CORS configuration in backend
- Verify proxy settings in `vite.config.js`

### Styling issues
```bash
# Rebuild Tailwind
npm run build
```

---

## 👥 Team

**Group No. 11**
- Bhavik Thumbadiya (110204126)
- Shiv Patel (110191927)
- Dhritiben Patel (110196105)
- Dhruvi Patel (110202575)
- Nishtha Pandya (110195567)

**Course**: COMP 8547 - Advanced Computing Concept  
**Professor**: Prof. Olena Syrotkina  
**University**: University of Windsor  
**Semester**: Fall 2025

---

## 📝 License

This project is created for academic purposes.

---

## 🙏 Acknowledgments

- React Team
- Vite Team
- Tailwind CSS
- Redux Toolkit
- Lucide Icons

---

**Frontend Version**: 1.0  
**Last Updated**: December 2025
