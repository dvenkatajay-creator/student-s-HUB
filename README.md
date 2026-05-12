# Student Hub - Unified Academic Resource Platform

A modern, comprehensive EdTech platform designed to help students excel in their academic journey. Built with React, Tailwind CSS, and Framer Motion for a stunning user experience.

## 🚀 Features

### Core Features
- **Subject-wise Notes Section** - Organized study materials by subject and chapter
- **Previous Year Question Papers** - Access to real exam papers for practice
- **Competitive Exam Resources** - Specialized content for EAMCET, JEE, NEET, UPSC
- **Practice Tests & Quiz Section** - Interactive quizzes with instant feedback
- **AI Study Assistant Chatbot** - 24/7 AI-powered learning companion
- **Smart Search Bar** - Find resources quickly and efficiently
- **Student Progress Tracking** - Monitor learning progress with detailed analytics
- **Resource Recommendation System** - Personalized content recommendations
- **User Login/Signup UI** - Secure authentication system
- **Upload & Share Notes Feature** - Collaborative learning environment

### Design Features
- **Modern Glassmorphism Style** - Beautiful frosted glass effects
- **Dark/Light Mode** - Toggle between themes seamlessly
- **Responsive Design** - Works perfectly on all devices
- **Sidebar Navigation** - Intuitive navigation system
- **Interactive Charts** - Visual representation of progress
- **Smooth Animations** - delightful micro-interactions
- **Professional Typography** - Clean, readable fonts

## 🛠️ Tech Stack

- **Frontend**: React 18.2.0
- **Styling**: Tailwind CSS 3.2.7
- **Animations**: Framer Motion 10.12.4
- **Routing**: React Router DOM 6.8.0
- **Icons**: Lucide React 0.263.1
- **Charts**: Recharts 2.5.0
- **Build Tool**: Create React App

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "KPMG&IBM Hackathon"
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── AIAssistant.js   # AI Chatbot component
│   ├── Header.js        # Navigation header
│   ├── LoadingSpinner.js # Loading animation
│   └── Sidebar.js       # Navigation sidebar
├── data/               # Mock data and constants
│   └── mockData.js      # Sample data for development
├── pages/              # Page components
│   ├── About.js        # About page
│   ├── CompetitiveExams.js # Competitive exams page
│   ├── Dashboard.js    # Main dashboard
│   ├── Home.js         # Landing page
│   ├── Login.js        # Login page
│   ├── Notes.js        # Notes page
│   ├── Profile.js      # User profile
│   ├── PYQ.js          # Previous year questions
│   ├── Quiz.js         # Quiz and tests
│   └── Signup.js       # Registration page
├── App.js              # Main app component
├── index.css           # Global styles
└── index.js            # Entry point
```

## 🎯 Pages Overview

### Home Page
- Hero section with compelling call-to-action
- Feature highlights
- Statistics showcase
- Testimonials
- How it works section

### Dashboard
- Welcome message with user stats
- Quick action cards
- Weekly study activity chart
- Recent activity feed
- Subject progress tracking
- Upcoming exams

### Notes Page
- Subject-wise organization
- Search and filter functionality
- Download and preview options
- Rating system
- Tags and metadata

### PYQ Page
- Previous year question papers
- Filter by subject, year, difficulty
- Download and preview
- Exam statistics

### Competitive Exams
- EAMCET, JEE, NEET, UPSC resources
- Exam-specific study materials
- Preparation tips
- Resource categorization

### Quiz Page
- Interactive quizzes
- Practice tests and mock exams
- Score tracking
- Recent quiz history
- Difficulty levels

### Profile Page
- User information
- Progress analytics
- Achievements
- Settings and preferences
- Leaderboard

### AI Assistant
- Real-time chat interface
- Quick action buttons
- Typing indicators
- Message history
- Minimize/maximize functionality

## 🎨 Design System

### Color Palette
- **Primary**: Blue gradient (#3b82f6 to #2563eb)
- **Secondary**: Purple gradient (#8b5cf6 to #7c3aed)
- **Success**: Green (#10b981)
- **Warning**: Yellow (#f59e0b)
- **Error**: Red (#ef4444)

### Typography
- **Font Family**: Inter
- **Weights**: 300, 400, 500, 600, 700, 800

### Components
- **Glass Effect**: `glass` utility class
- **Card Hover**: `card-hover` for interactive elements
- **Gradients**: `gradient-primary`, `gradient-secondary`
- **Text Gradient**: `text-gradient` for headings

## 🔐 Authentication

The app includes a complete authentication system:
- Login/Signup forms with validation
- Demo account for testing:
  - Email: `demo@studenthub.com`
  - Password: `demo123`
- Session management with localStorage
- Protected routes

## 🤖 AI Assistant

Features an intelligent chatbot that:
- Provides study assistance
- Answers academic questions
- Offers learning tips
- Available 24/7
- Supports multiple conversation contexts

## 📊 Data Visualization

Interactive charts using Recharts:
- Weekly study activity (Line Chart)
- Subject progress (Bar Chart)
- Progress distribution (Pie Chart)
- Responsive and animated

## 🌙 Dark Mode

Complete dark mode implementation:
- Toggle between light and dark themes
- Persistent theme preference
- Smooth transitions
- Optimized color schemes

## 📱 Responsive Design

- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px)
- Collapsible sidebar for mobile
- Touch-friendly interactions
- Optimized layouts for all screen sizes

## 🚀 Performance

- Lazy loading components
- Optimized animations
- Efficient state management
- Minimal bundle size
- Fast loading times

## 🔧 Customization

### Adding New Pages
1. Create component in `src/pages/`
2. Add route in `App.js`
3. Update navigation in `Sidebar.js`

### Adding New Components
1. Create component in `src/components/`
2. Export and import where needed
3. Follow existing naming conventions

### Updating Mock Data
Edit `src/data/mockData.js` to:
- Add new subjects
- Update quiz questions
- Modify user progress data
- Add new resources

## 🎯 Hackathon Ready

This project is designed to impress at hackathons with:
- Professional UI/UX design
- Comprehensive feature set
- Smooth animations and transitions
- Real-world functionality
- Scalable architecture
- Clean, maintainable code

## 📝 Future Enhancements

- Real-time collaboration features
- Video conferencing for study groups
- Advanced AI capabilities
- Mobile app development
- Backend integration
- Payment system for premium features

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- React team for the amazing framework
- Tailwind CSS for the utility-first CSS framework
- Framer Motion for beautiful animations
- Lucide React for the icon library
- Recharts for data visualization

---

**Built with ❤️ for students, by students**
