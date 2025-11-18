# Tasks: Love the Sein

**Last Updated:** 2025-11-18

---

## 🎯 Current Sprint: Web Development Setup

### In Progress
- None yet

### Pending

#### Phase 2: Web Project Setup
  
- [ ] **Design UI/UX mockups** (Added: 2025-11-18)
  - Sketch main screens (menu, question, results, stats)
  - Define navigation flow
  - Choose visual style and color palette (90s nostalgia, clean modern)
  - Create icon/asset list for categories
  
- [ ] **Set up question database structure** (Added: 2025-11-18)
  - Decide on format (JSON, spreadsheet, SQLite)
  - Define question schema (question, answers, correct answer, category, difficulty, episode reference)
  - Create template for adding questions
  - Set up version control for question content
  
- [ ] **Start building question content** (Added: 2025-11-18)
  - Research episode guide and scripts (seinfeldscripts.com)
  - Create first 50 questions (mix of difficulties and categories)
  - Verify all answers with episode references
  - Test questions with other Seinfeld fans for quality

- [ ] **Set up web project structure** (Added: 2025-11-18)
  - Create folder structure (css/, js/, data/, assets/)
  - Create index.html with basic HTML5 structure
  - Create main.css for styling foundation
  - Create app.js for main application logic
  - Set up responsive design foundation
  
- [ ] **Create questions database structure** (Added: 2025-11-18)
  - Design JSON schema for questions
  - Create questions.json template file
  - Define fields: question, answers[], correctAnswer, category, difficulty, episodeRef, funFact
  - Add sample questions for testing
  
- [ ] **Build first 50 questions** (Added: 2025-11-18)
  - Research episodes using seinfeldscripts.com
  - Create mix of difficulties (20 Easy, 20 Medium, 10 Hard)
  - Cover multiple categories (quotes, characters, episodes)
  - Verify all answers with episode references
  - Test questions with friends for quality

#### Phase 3: Core Game Development

- [ ] **Implement question display system** (Added: 2025-11-18)
  - Load questions from JSON file
  - Display question text and answer options
  - Handle answer selection
  - Show correct/incorrect feedback
  
- [ ] **Build scoring system** (Added: 2025-11-18)
  - Track correct/incorrect answers
  - Calculate points with difficulty multipliers
  - Implement streak bonuses
  - Display current score during game
  
- [ ] **Add timer functionality** (Added: 2025-11-18)
  - 15-second countdown per question
  - Visual timer display
  - Auto-advance when time expires
  - Optional sound effect at 5 seconds
  
- [ ] **Create navigation and menus** (Added: 2025-11-18)
  - Main menu screen
  - Game mode selection
  - Settings screen (sound on/off, difficulty)
  - Results/stats screen
  
- [ ] **Implement Quick Play mode** (Added: 2025-11-18)
  - 10 random questions
  - Mixed difficulty
  - Session results at end
  - Play again option

#### Phase 4: Polish & Testing

- [ ] **Add responsive design** (Added: 2025-11-18)
  - Test on iPhone Safari
  - Test on iPad
  - Test on Android Chrome
  - Test on desktop browsers
  - Fix layout issues
  
- [ ] **Add visual polish** (Added: 2025-11-18)
  - Animations for transitions
  - Visual feedback for correct/incorrect
  - Loading states
  - Smooth scrolling
  
- [ ] **Test LocalStorage** (Added: 2025-11-18)
  - Save game progress
  - Save stats
  - Test data persistence
  - Handle storage errors gracefully
  
- [ ] **Family/friends testing** (Added: 2025-11-18)
  - Get feedback on difficulty
  - Test on their devices
  - Fix reported bugs
  - Adjust based on feedback

---

## ✅ Completed
- [x] **Project initialization** (Completed: 2025-11-18)
  - Created PLANNING.md
  - Created PRD.md
  - Created TASK.md
  - Created README.md

- [x] **Decide on game type/genre** (Completed: 2025-11-18)
  - Researched popular mobile game types
  - Considered what fits Seinfeld content best
  - **DECISION: Trivia/Quiz Game**
  - Rationale: Leverages abundant content from 9 seasons, quick to develop MVP, highly replayable, perfect for mobile sessions

- [x] **Create game design document** (Completed: 2025-11-18)
  - Created GAME_DESIGN.md
  - Defined core gameplay loop (question → answer → feedback → score)
  - Outlined game mechanics (multiple choice, timer, scoring, streaks)
  - Listed content requirements (500+ questions for MVP)
  - Defined question types and categories
  - Designed progression system (achievements, unlockables)
  - Updated PRD.md with specific trivia game features

- [x] **Research copyright and fair use** (Completed: 2025-11-18)
  - Researched fair use guidelines and precedent cases
  - Found Castle Rock Entertainment v. Carol Publishing case (direct precedent)
  - Documented legal risks and options in COPYRIGHT_RESEARCH.md
  - **DECISION: Private use only** - no public distribution
  - Practical risk assessment: Very low for private, non-commercial use
  - Can use full Seinfeld content for personal/family enjoyment

- [x] **Choose tech stack and platform** (Completed: 2025-11-18)
  - Evaluated: iOS app vs. web-based
  - Considered: distribution method, development complexity, reach
  - **DECISION: Web-based application (HTML/CSS/JavaScript)**
  - Rationale: Works on all devices, easier to share with family, simpler development, no app store needed
  - Updated PLANNING.md and PRD.md with web architecture
  - Defined file structure and technical approach

---

## 🔍 Discovered During Work
[Tasks discovered during development will be added here]

---

## 📋 Notes

- This is a passion project with no fixed deadline
- Tasks can be completed at a comfortable pace
- Priority is quality and enjoyment over speed
- Legal/copyright research should be done early to avoid wasted work

