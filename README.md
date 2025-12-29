CustomForces is a full-stack web application designed for competitive programmers who want to practice effectively.
It automatically creates custom Codeforces contests by intelligently selecting unsolved problems based on your preferences, difficulty level, and topics.

🎲 Smart Problem Selection - No more manually searching for practice problems
👥 Team Support - Practice with friends in team mode
📊 Performance Analytics - Track your improvement with detailed graphs
⏱️ Real-time Tracking - Live contest progress monitoring
🎯 Customizable - Fine-tune difficulty, tags, and contest duration


✨ Features
🎮 Contest Creation

Intelligent Problem Selection: Automatically fetches unsolved problems from Codeforces
Multiple Distribution Modes:

Even distribution across rating range
Random distribution
Manual difficulty specification per problem


Rich Customization:

📊 Rating range: 800-3500
🔢 Questions: 1-10 problems
⏰ Duration: 30 min - 5 hours
📅 Recency filter: 2018 onwards
🏷️ Topic filtering: 35+ tags
🔀 Shuffle option



👥 Team Management

Create and save teams (2-3 members)
Auto-fill IDs from saved teams
Team-based contest history
Duplicate handle prevention

📈 Performance Analytics
Four comprehensive graphs powered by Plotly.js:

Rating vs Problems Solved - Track your rating journey
Question Rating vs Avg. Time - Analyze solving efficiency
Division vs Median Rating Change - Contest type performance
Division vs Average Rank - Ranking trends

🔐 Authentication & Verification

Google OAuth integration via NextAuth.js
Unique Codeforces handle verification system
Secure session management (30-day validity)

🔔 Additional Features

Real-time contest status updates (30-second polling)
Notification system for feedback responses
Contest history tracking
Feedback portal with star ratings
One-click contest link sharing


🛠️ Built With
Frontend:

Next.js 14 - React Framework
React 18 - UI Library
Tailwind CSS - Styling
Plotly.js - Data Visualization
React Icons - Icons

Backend:

Next.js API Routes - Serverless APIs
MongoDB - Database
Mongoose - ODM
NextAuth.js - Authentication
Codeforces API - Problem Data

Deployment:

Vercel - Hosting
Vercel Analytics - Performance Monitoring


🚀 Getting Started
Prerequisites

Node.js 18 or higher
MongoDB database (local or Atlas)
Google OAuth credentials (Get them here)

Installation

Clone the repository

bash   git clone https://github.com/priyanshyou/CustomForces.git
   cd CustomForces-master

Install dependencies

bash   npm install

Set up environment variables
Create a .env file in the root directory:

env   MONGODB_URI=your_mongodb_connection_string
   GOOGLE_CLIENT_ID=your_google_oauth_client_id
   GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your_nextauth_secret_key

Note: Generate NEXTAUTH_SECRET using: openssl rand -base64 32


Run the development server

bash   npm run dev

Open your browser
Navigate to http://localhost:3000
