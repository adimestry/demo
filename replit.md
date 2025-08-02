# Overview

This is a full-stack TypeScript React application for menstrual health tracking called "GynoCare". The application allows users to log their menstrual periods, track symptoms and moods, view calendar-based cycle visualizations, generate health statistics, and manage security settings. It follows a modern web architecture with a React frontend, Express.js backend, and PostgreSQL database using Drizzle ORM.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **UI Library**: Shadcn/UI components built on Radix UI primitives with Tailwind CSS for styling
- **Routing**: Wouter for client-side routing with authenticated and unauthenticated route separation
- **State Management**: TanStack React Query for server state management and caching
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Authentication**: Firebase Authentication for user management
- **Charts**: Chart.js for data visualization and statistics
- **Mobile-First Design**: Responsive design with bottom navigation for mobile users

## Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js (legacy API endpoints)
- **Primary Data Storage**: Firebase Firestore for all health tracking data
- **Session Management**: Firebase Authentication handles all user sessions
- **API Design**: Direct Firebase integration on frontend with real-time data synchronization
- **Development Setup**: Vite middleware integration for seamless development experience
- **Build Process**: ESBuild for server-side bundling and optimized production builds

## Database Schema (Firebase Firestore Collections)
- **users**: User profile information linked to Firebase authentication
- **periods**: Core entity for menstrual period tracking with symptoms, flow intensity, mood, and notes
- **dailyLogs**: Daily health logging including mood, symptoms, energy levels, and sleep tracking
- **medicines**: Medicine management with dosage, frequency, and reminder settings
- **medicineIntakes**: Daily medicine intake tracking and compliance monitoring
- **reminders**: User-configurable notifications for periods, ovulation, and medications
- **userSettings**: Privacy and personalization preferences including PIN protection and biometric settings
- **pregnancies**: Pregnancy tracking with due dates and milestone monitoring
- **pregnancyLogs**: Daily pregnancy logs with weight, symptoms, and health metrics

## Authentication & Authorization
- **Primary Authentication**: Firebase Authentication handles user registration, login, and session management
- **Database Integration**: Custom user records in PostgreSQL linked via Firebase UID
- **Protected Routes**: Client-side route protection based on Firebase authentication state
- **Privacy Features**: Optional PIN protection and biometric authentication for app access

## Key Features Implementation
- **Period Logging**: Comprehensive period entry with flow intensity, symptoms, mood tracking, and medication notes
- **Calendar View**: Visual cycle calendar showing period days, fertile windows, and ovulation predictions
- **Statistics Dashboard**: Data visualization of cycle patterns, average lengths, and health trends
- **Predictive Analytics**: Next period predictions based on historical cycle data
- **Privacy Controls**: PIN and biometric protection options for sensitive health data

# External Dependencies

## Database & Storage
- **Firebase Firestore**: Primary NoSQL database for all health tracking data with real-time synchronization
- **Firebase Authentication**: Complete user authentication and session management
- **Legacy PostgreSQL**: Neon Database (deprecated, migrated to Firebase)

## Authentication
- **Firebase Authentication**: Complete authentication solution including user registration, login, password reset, and session management
- **Firebase Web SDK**: Client-side Firebase integration

## UI & Styling
- **Shadcn/UI**: Pre-built React component library based on Radix UI
- **Radix UI**: Headless UI primitives for accessible components
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography

## Development & Build Tools
- **Vite**: Frontend build tool and development server
- **TypeScript**: Static type checking for both client and server code
- **ESBuild**: Fast JavaScript bundler for production builds
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation library

## Data & Visualization
- **TanStack React Query**: Server state management, caching, and synchronization
- **Chart.js**: Data visualization library for health statistics
- **Date-fns**: Date manipulation and formatting utilities