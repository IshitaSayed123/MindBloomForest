# MindBloomForest
🌳🧠 MindBloom Forest
https://bloom-mind-forest.lovable.app/
A full-stack, nature-inspired brain development web application designed to improve memory, logical thinking, focus, and strategic decision-making in a calm and engaging way.
MindBloom Forest creates a peaceful digital forest where users grow their cognitive abilities through interactive games and real-time progress tracking.

🌿 Features
🌸 10 Fully Functional Brain Games
🧠 Memory, Logic & Strategy Training
🌱 Growth Points & Level System (Seed → Wisdom Forest)
📊 Real-Time Score Tracking
🔐 JWT Authentication
📁 MongoDB Database Integration
🤖 AI Nature Guide (Personalized Suggestions)
🎨 Animated Nature-Themed UI (Parallax Forest Background)
📈 Dashboard with Analytics & Achievements 

🎮 Game Modules
Bloom Memory Garden
Honey Trail Recall
River Flow Logic
Forest Path Reasoning
Rainbow Pattern Builler
Turtle Timing Challenge
Leaf Shadow Match
Sunlight Strategy Puzzle
Bird Sound Memory
Eco Balance Builder
Each game:
Has working Start / Submit / Restart buttons
Validates answers properly
Updates Growth Points
Saves results to database
Updates user level automatically

🏗 Architecture
MindBloom Forest uses a modular architecture with a shared game engine:
initializeGame(gameType)
validateAnswer(gameType, userAnswer)
calculateScore()
submitGameResult()
updateGrowthAndLevel()
All games use a central API:
POST /api/game/submit

This ensures:
Clean logic
Reusable structure
Easy scalability
Stable score management

📊 Level System
Growth Points	Level
0 – 100	Seed 🌱
100 – 300	Sapling 🌿
300 – 600	Young Tree 🌳
600+	Wisdom Forest 🌲

Growth Points are updated automatically after every game submission.
🛠 Tech Stack
Frontend
Next.js
Tailwind CSS
Framer Motion
React Hooks
Zustand (State Management)
Backend
Node.js
Express.js
REST APIs
Database
MongoDB with Mongoose
Authentication
JWT
bcrypt
HttpOnly Cookies
AI Integration
OpenAI API

📁 Folder Structure (Example)
/client
  /components
  /pages
  /games
  /store
/server
  /models
  /routes
  /controllers
  /middleware
🔐 Environment Variables

