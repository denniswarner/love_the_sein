# Game Design Document: Love the Sein
## Seinfeld Trivia Game

**Game Type:** Trivia/Quiz Game  
**Platform:** iOS (iPhone)  
**Genre:** Casual, Trivia, Fan Game  
**Target Audience:** Seinfeld fans of all ages  
**Session Length:** 2-10 minutes per session  

---

## 🎮 Core Game Concept

**Elevator Pitch:**  
"Test your Seinfeld knowledge! Answer questions about quotes, episodes, characters, and iconic moments from all 9 seasons. Can you become the ultimate Seinfeld expert?"

---

## 🎯 Core Gameplay Loop

1. Player launches game → sees main menu
2. Player selects game mode
3. Player answers trivia questions (multiple choice)
4. Player receives immediate feedback (correct/incorrect)
5. Player sees score/results at end of round
6. Player unlocks new content/achievements
7. Player returns for more (daily challenges, new categories)

**Session Structure:**
- Quick Mode: 10 questions (2-3 minutes)
- Classic Mode: 25 questions (5-7 minutes)  
- Marathon Mode: 50 questions (10-15 minutes)

---

## ❓ Question Types & Categories

### Question Formats

1. **Multiple Choice** (Primary format)
   - Question with 4 answer options
   - Example: "What is George's ATM code?"
     - A) BOSCO ✓
     - B) COSTANZA
     - C) BOSCOE
     - D) PASSWORD

2. **"Who Said It?"**
   - Quote displayed, select which character said it
   - 4 options: Jerry, Elaine, George, Kramer (+ occasional others)
   - Example: "These pretzels are making me thirsty!"

3. **Episode Identification**
   - Describe a scene or plot point
   - Player selects episode name from 4 options
   - Example: "In which episode does George eat a pastrami sandwich?"

4. **Complete the Quote**
   - First part of famous quote shown
   - Player selects the correct ending
   - Example: "No soup for _____!"

5. **True/False** (Bonus rounds)
   - Quick-fire true/false questions
   - Example: "True or False: Jerry dated a woman who had 'man hands'"

### Content Categories

- **Quotes & Catchphrases** (Easy-Medium)
- **Episode Plots** (Medium)
- **Character Details** (Easy-Hard)
- **Relationships & Dating** (Medium)
- **Jobs & Careers** (Medium)
- **Seinfeld Universe** (Locations, recurring characters) (Medium-Hard)
- **Guest Stars** (Hard)
- **Minor Details** (Hard) - "What color was the shirt in X episode?"
- **Season-Specific** (Seasons 1-9 individual categories)
- **The Main Four** (Jerry, Elaine, George, Kramer deep dives)

### Difficulty Levels

- **🟢 Easy:** Common quotes, main character facts, famous episodes
- **🟡 Medium:** Episode-specific plots, secondary characters, less famous quotes
- **🔴 Hard:** Obscure details, minor character names, specific season/episode numbers
- **⚫ Expert:** Deep cuts, background details, continuity facts

---

## 🎨 User Interface & Screens

### Main Menu
```
┌─────────────────────────┐
│   LOVE THE SEIN 🥨      │
│                         │
│   [Play]                │
│   [Daily Challenge]     │
│   [Categories]          │
│   [Achievements]        │
│   [Stats]               │
│   [Settings]            │
│                         │
│   "Yada yada yada..."   │
└─────────────────────────┘
```

### Question Screen
```
┌─────────────────────────┐
│ Question 5/10           │
│ Category: Quotes 🟡     │
│                         │
│ What is Kramer's first  │
│ name?                   │
│                         │
│ [A] Cosmo              │
│ [B] Stanley            │
│ [C] Martin             │
│ [D] Bob                │
│                         │
│ ⏱️ 15 seconds          │
│ ⭐⭐⭐ 3/5 correct      │
└─────────────────────────┘
```

### Results Screen
```
┌─────────────────────────┐
│    GREAT GAME!          │
│                         │
│   🎯 8/10 Correct       │
│   ⏱️ Avg: 8 sec/Q      │
│   🏆 +50 points         │
│                         │
│   Accuracy: 80%         │
│   New Badge Unlocked!   │
│   "Master of Domain" 🏅 │
│                         │
│   [Play Again]          │
│   [Share Score]         │
│   [Main Menu]           │
└─────────────────────────┘
```

---

## 🏆 Progression & Rewards

### Scoring System
- **Correct Answer:** Base 10 points
- **Speed Bonus:** +1-5 points (faster = more points)
- **Streak Bonus:** Consecutive correct answers multiply score
  - 3 in a row: 1.5x
  - 5 in a row: 2x
  - 10 in a row: 3x
- **Difficulty Multiplier:**
  - Easy: 1x
  - Medium: 1.5x
  - Hard: 2x
  - Expert: 3x

### Achievements/Badges
- **Episode Expert:** Answer 50 episode-related questions correctly
- **Quote Master:** Get 100 quote questions correct
- **The Master of Domain:** Answer 25 questions in a row correctly
- **Festivus for the Rest of Us:** Play on December 23rd
- **No Soup For You:** Get 10 questions wrong in a row (humorous)
- **Real and Spectacular:** Reach 10,000 total points
- **Spongeworthy:** Complete 100 total games
- **Serenity Now:** Answer all questions in a round in under 5 seconds each
- **Season Champion:** Complete all questions from one season with 90%+ accuracy
- **The Four:** Unlock all character-specific achievements

### Unlockables
- **New Categories:** Unlock harder categories as you progress
- **Fun Facts:** After correct answers, show a fun fact about the episode/quote
- **Character Avatars:** Unlock profile pictures of characters
- **Quote Library:** Build a collection of all quotes you've encountered
- **Episode Guide:** Unlock episode descriptions and details as you play

### Stats Tracking
- Total games played
- Overall accuracy percentage
- Favorite category
- Fastest answer time
- Current streak
- Total points earned
- Badges earned
- Questions answered by difficulty

---

## 🎮 Game Modes

### 1. Quick Play (Default)
- 10 random questions
- Mixed difficulty
- Mixed categories
- 15 seconds per question
- Good for: casual play, short sessions

### 2. Category Challenge
- Choose a specific category
- 25 questions from that category
- Progressive difficulty (starts easy, gets harder)
- 20 seconds per question
- Good for: testing knowledge of specific topics

### 3. Daily Challenge
- New set of 10 questions each day
- Same questions for all players
- Can share scores
- One attempt per day
- Mixed difficulty
- Good for: daily engagement, competition

### 4. Marathon Mode
- 50 questions
- All difficulties
- All categories
- No time limit (optional)
- Good for: dedicated fans, long play sessions

### 5. Survival Mode (Post-MVP)
- Keep going until you get one wrong
- Questions get progressively harder
- See how long you can last
- Leaderboard for longest streaks

### 6. Time Attack (Post-MVP)
- Answer as many questions as possible in 2 minutes
- Fast-paced
- Only 4 seconds per question

---

## 🎵 Audio & Feedback

### Sound Effects
- **Correct Answer:** Upbeat "ding" or Seinfeld bass riff
- **Wrong Answer:** Gentle "buzz" (not harsh)
- **New Badge:** Celebration sound
- **Button Taps:** Subtle click
- **Timer Warning:** Subtle tick at 5 seconds remaining
- **Streak Milestone:** Special "achievement unlocked" sound

### Music (Optional)
- Seinfeld theme bass line for menu (if legally allowed)
- Upbeat, jazzy background music during gameplay
- Option to turn off music but keep SFX

### Visual Feedback
- **Correct:** Green highlight, checkmark animation
- **Incorrect:** Red highlight, show correct answer
- **Streak:** Particle effects, screen shake for big streaks
- **New Badge:** Slide-in animation with badge graphic

---

## 📊 Content Requirements for MVP

### Minimum Content (Launch)
- **500 total questions** across all categories
  - 200 Easy
  - 200 Medium
  - 80 Hard
  - 20 Expert

### Distribution by Category
- Quotes & Catchphrases: 150 questions
- Episode Plots: 100 questions
- Character Details: 100 questions
- Relationships: 50 questions
- Jobs & Careers: 50 questions
- Seinfeld Universe: 30 questions
- Minor Details: 20 questions

### Question Quality Standards
- All questions must be verifiable (can cite episode/season)
- No trick questions or unfair "gotchas"
- Multiple choice options should be plausible
- Avoid extremely obscure details for Easy/Medium

---

## 🚀 MVP Feature Priority

### Must Have (MVP)
- ✅ Quick Play mode (10 questions)
- ✅ Multiple choice questions
- ✅ "Who Said It?" format
- ✅ Minimum 500 questions
- ✅ 3-4 core categories
- ✅ Score tracking (session)
- ✅ Timer (15 seconds per question)
- ✅ Basic stats screen
- ✅ Settings (sound on/off, difficulty)
- ✅ Tutorial/How to Play

### Should Have (Post-MVP v1.1)
- Daily Challenge mode
- Achievement system (10+ badges)
- All 8+ categories
- Category selection
- Persistent stats tracking
- Quote library
- Fun facts after answers
- Marathon mode

### Nice to Have (Future versions)
- Survival mode
- Time Attack mode
- Leaderboards
- Share to social media
- iCloud sync
- Character avatars
- Episode guide
- Hints system
- Friend challenges

---

## 🎯 What Makes This Fun?

1. **Nostalgia:** Relive favorite moments from the show
2. **Knowledge Test:** Prove you're the ultimate fan
3. **Quick Sessions:** Perfect for commute or break
4. **Always Learning:** Fun facts teach even super-fans new things
5. **Replayability:** 500+ questions, daily challenges
6. **Progression:** Unlocking content and achievements
7. **Variety:** Different question formats and categories
8. **No Pressure:** Wrong answers are OK, humor embraced

---

## 🎨 Visual Style Direction

### Theme
- Clean, modern interface with 90s nostalgia touches
- Color palette inspired by Jerry's apartment and Monk's Café
  - Navy blue, red, cream/beige, hints of yellow
- Typography: Sans-serif, readable, slightly retro feel

### Imagery
- Character silhouettes or simple illustrations (avoid direct show images)
- Icon-based categories (coffee cup for Monk's, briefcase for Jobs, etc.)
- Minimalist approach to avoid copyright issues

### Animations
- Smooth, snappy transitions
- Bouncy button presses
- Satisfying correct/incorrect feedback
- Particle effects for achievements

---

## 📱 User Experience Flow

```
App Launch
    ↓
[First Time] → Tutorial → Quick Play Demo
    ↓
Main Menu
    ↓
Select Mode → [Quick Play / Daily Challenge / Categories]
    ↓
Game Session (10-50 questions)
    ↓
Results Screen
    ↓
[New Badge?] → Badge Unlock Screen
    ↓
Return to Main Menu / Play Again
```

---

## 🔄 Engagement & Retention

### Daily Return Incentives
- Daily Challenge (new each day)
- Streak tracking (consecutive days played)
- Daily badge progress notifications

### Weekly Goals
- "Answer 100 questions this week" challenge
- Special weekend modes

### Long-term Goals
- Complete all categories
- Unlock all badges
- Reach certain point thresholds
- 90%+ accuracy achievement

---

## ⚠️ Important Considerations

### Copyright & Fair Use
- No direct screenshots or images from show
- Quote questions cite episodes for reference
- Include disclaimer: "Unofficial fan game"
- Research fair use before including audio from show

### Accessibility
- Large, tappable buttons
- High contrast text
- Option to increase font size
- Colorblind-friendly color choices
- Support VoiceOver (iOS accessibility)

### Performance
- Instant question loading
- Smooth 60 FPS animations
- Small app size (< 100 MB if possible)
- Works offline (all content local)

---

## 📝 Next Steps

1. ✅ Game type decided (Trivia)
2. ✅ Core mechanics defined
3. ⏭️ Choose tech stack
4. ⏭️ Create visual mockups
5. ⏭️ Start building question database
6. ⏭️ Prototype core question/answer flow
7. ⏭️ User testing with friends

---

**Last Updated:** 2025-11-18  
**Status:** Design Complete - Ready for Development

