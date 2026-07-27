## TeamSketcher - Real-Time Collaborative Whiteboard

A production-grade collaborative drawing platform with real-time synchronization, password-protected rooms, and hand-drawn aesthetics.

**Table of Contents**
- Features
- Technology Stack
- Running the Project
- Environment Variables
- Development Commands

**Features**
- Real-time Collaboration- Liveblocks CRDT for conflict-free multi-user drawing 
- Password-Protected Rooms- Create private rooms with secure access
- Live Cursors & Presence- See who's drawing in real-time with user identities
- Drawing Tools- Rectangle, ellipse, line, arrow, and freehand 
- Properties Panel- Customize stroke color, fill color, fill style, stroke width, roughness, and opacity 
- Responsive UI- Fully functional on desktop and mobile devices 
- Secure Authentication- JWT-based room access with bcrypt password hashing 
- Persistent Storage- Room data stored in Upstash Redis 

**Technology Stack**
- Framework Next.js 16 (App Router) 
- Language TypeScript (strict mode) 
- UI Library React 19 
- Styling Tailwind CSS 4 
- Real-time Sync Liveblocks (WebSocket + CRDT) 
- Backend Next.js API Routes (serverless) 
- Database Upstash Redis (serverless) 
- Authentication JWT + bcrypt 
- Canvas Rendering rough.js 

**Running the Project**

Prerequisites
- Node.js: v20.x or higher
- npm: v10.x or higher

 Installation

```bash
GitHub repository https://github.com/himanshukumarmishra04/TeamSketcher-Collaborative-Whiteboard-Project
cd TeamSketcher

Install dependencies
npm install

Start development server
npm run dev

Open http://localhost:3000 to view the application.

npm run dev: Start development server
npm run build: Build for production
npm run start: Start production server
```

**Environment Variables**
- UPSTASH_REDIS_REST_URL="https://integral-grub-171843.upstash.io"
- UPSTASH_REDIS_REST_TOKEN="gQAAAAAAAp9DAAIgcDJmZWQxZjAzOWRiZmQ0MTE0OGJmMjNjZjc4ZWYxNjhhMw"
- LIVEBLOCKS_SECRET_KEY=sk_dev_dpVk6jfruOOVPf9s-O31Z3u5DdpajBvw5y0aF4xRrdmWDukcautt0_Pw1C_VgAZ8
- JWT_SECRET=JWT_SECRET_TOKEN

**Development Commands**
```bash
npm run dev: Start development server
npm run build: Build for production
npm run start: Start production server
```

