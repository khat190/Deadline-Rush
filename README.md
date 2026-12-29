# Deadline Rush

### One day. Three responsibilities. Endless distractions. Can you make it to the end?

A student-life survival game about assignments, examinations, group projects, and the constant struggle to balance productivity with personal well-being.

**[PLAY DEADLINE RUSH](https://www.deadlinerush.app/)** | **[EXPLORE THE SOURCE CODE](https://github.com/khat190/Deadline-Rush)**

---

## The Story

It's 8:00 AM.

You wake up to a room full of responsibilities. An assignment needs to be submitted, an examination is approaching, and your group project isn't going to complete itself.

You have one day to get everything done.

But there's a catch.

Your energy won't last forever. Your phone won't stop buzzing. Taking a break costs time, and ignoring your responsibilities has consequences.

Welcome to Deadline Rush.

A game inspired by the everyday chaos of student life, where every decision matters and surviving the day is an achievement of its own.

---

## Your Day Begins Here

### 1. Welcome to Your Day

![Start Screen](screenshots/start_page.png)

Every day begins with a plan.

The game introduces your three academic responsibilities and the rules of survival.

Your objectives:

- Complete all three levels of the assignment.
- Complete all three levels of examination preparation.
- Finish all three levels of the group project.
- Submit your assignment before 8:00 PM.
- Complete your group project before 10:00 PM.
- Survive until the day ends at 11:00 PM.

Manage your time, watch your energy, and don't let stress take over.

### 2. Your Room, Your Responsibilities

![Main Gameplay](screenshots/game_starts.png)

This is your workspace for the day.

You control a student character inside an interactive bedroom. Different objects around the room represent different activities.

- Laptop: Work on your assignment.
- Books: Prepare for your examination.
- Group project board: Work on your team project.
- Bed: Take a nap and restore energy.
- Coffee: Prepare a cup of coffee.
- Phone: Check messages and notifications.

Move using WASD or the arrow keys. You can also click the interaction labels around the room.

Press ENTER or E near an object to interact with it.

Your progress is displayed on the right side of the screen, while your time, energy, and stress are tracked at the top.

---

## Three Responsibilities. Three Different Challenges.

Each academic responsibility contains three levels. Completing them requires more than simply clicking through tasks.

### 3. Assignment: Paper Catch

![Assignment Minigame](screenshots/assignment.png)

Your assignment isn't going to finish itself.

Enter the Paper Catch minigame and collect falling pages while avoiding distracting red phones.

The objective changes with each level:

- Level 1: Collect 8 pages.
- Level 2: Collect 10 pages.
- Level 3: Collect 12 pages.

You have limited hearts, so avoid the distractions and collect enough pages to complete each level.

**Controls:** Arrow keys, A and D, or mouse movement.

### 4. Examination Preparation: Memory Cards

![Examination Preparation](screenshots/exam_prep.png)

Time to test your memory.

The examination preparation activity is a matching game where you must identify and match identical cards.

The difficulty increases as you progress:

- Level 1: Match 4 pairs.
- Level 2: Match 6 pairs.
- Level 3: Match 8 pairs.

Pay attention to the cards you've already seen. Incorrect matches cost you hearts, so remember carefully.

### 5. Group Project: Teamwork Makes the Dream Work

![Group Project](screenshots/group_project.png)

Group projects. Probably the most unpredictable part of student life.

This activity is different from the other two. Before beginning, you must set up your team.

Give your project a title and introduce your three teammates, each with a different strength:

- Teammate 1: Design.
- Teammate 2: Research.
- Teammate 3: Writing.

Then work through three stages:

**Level 1 — Assign the Parts**

Distribute responsibilities among your teammates according to their strengths.

**Level 2 — Project Decisions**

Make decisions about how your team should approach its work.

**Level 3 — Team Quiz**

Test your understanding of the project through a final team challenge.

Your group project is due at 10:00 PM. Don't leave everything until the last minute.

---

## Surviving the Day: Energy, Breaks and Distractions

Completing your responsibilities takes effort. You need to manage your resources just as carefully as your academic tasks.

### 6. Running Low on Energy? Take a Nap.

![Nap Time](screenshots/nap_time.png)

You cannot keep working endlessly.

When your energy gets low, head to your bed and choose a nap duration.

You can choose between:

- 30-minute nap.
- 60-minute nap.
- 90-minute nap.

Longer naps restore more energy, but they also consume more of your precious time.

Napping can also help reduce stress.

Sometimes, taking a break is the most productive decision you can make.

### 7. Need a Quick Boost? Grab Some Coffee.

![Coffee Break](screenshots/sip_coffe.png)

Not everyone has time for a long nap.

You can also prepare coffee to restore energy.

But there's a catch.

Making coffee involves a timing challenge. Stop the moving indicator in the target zone to get a better result.

And remember:

**The third cup of coffee will crash your energy!**

So think twice before reaching for another cup.

### 8. Your Phone Is Another Distraction

Throughout the day, your phone can receive messages and notifications.

Some are from friends, some involve your responsibilities, and others are simply distractions.

You decide whether to respond, decline, or ignore them.

But remember: checking your phone also takes time, and your deadlines aren't going to wait.

---

## How Will Your Day End?

Three possible outcomes await you.

Your ending depends on how you manage your responsibilities, time, and energy.

### 1. The Balanced Student

You did it!

You completed all three academic responsibilities before the day ended at 11:00 PM.

You managed your energy, made time for breaks, and successfully navigated the challenges of the day.

You didn't just finish your work. You managed to maintain a balance.

**Congratulations. You survived the day!**

### 2. Burnout

You pushed yourself too far.

Your energy reached zero before you could complete all your responsibilities.

You had things left to do, but you simply couldn't keep going.

A reminder that productivity without rest comes at a cost.

**You ran out of energy before you ran out of work.**

### 3. Deadline Disaster

The clock ran out.

It is 11:00 PM, and you still have unfinished responsibilities.

Maybe you spent too much time on distractions. Maybe you underestimated your workload. Maybe you simply couldn't manage everything in time.

Whatever the reason, the day is over.

**The deadlines won this time.**

---

## Built With

Deadline Rush was developed as a browser-based game using:

| Technology | Purpose |
|---|---|
| JavaScript | Game logic and interactions |
| Phaser 3 | Game framework |
| Vite | Development and build tooling |
| HTML5 | Game structure |
| CSS3 | Interface and styling |
| Google Gemini API | Optional AI-powered interactions |
| Vercel | Deployment and hosting |

---

## Running the Project Locally

Want to explore the code or contribute to the game?

### Prerequisites

- Node.js 18 or later.
- npm.
- Git.

### Installation

**1. Fork the repository.**

**2. Clone your fork:**

```bash
git clone https://github.com/YOUR-USERNAME/Deadline-Rush.git
```

**3. Navigate to the game directory:**

```bash
cd Deadline-Rush/game
```

**4. Install dependencies:**

```bash
npm install
```

**5. Configure optional AI functionality.**

Create a `.env` file using the provided `.env.example` and add your Gemini API key if required.

```env
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-flash-latest
```

AI functionality is optional. The game includes built-in fallback content and can run without an API key.

Never commit your `.env` file or expose API keys in client-side code.

**6. Start the development server:**

```bash
npm run dev
```

Open the local URL provided by Vite.

---

## Contributing

Deadline Rush is now open to community contributions!

The game started as a hackathon project, but there's plenty of room to expand it.

We welcome developers, game designers, students, and anyone with creative ideas.

Some areas we'd love to explore:

- New levels and additional minigames.
- More student-life scenarios.
- New characters and interactions.
- Additional rooms and environments.
- More interesting phone notifications and events.
- Improved animations and visual effects.
- UI/UX improvements.
- New gameplay mechanics and challenges.
- Bug fixes and performance improvements.

**Have an idea for a new level but don't know how to code it? That's absolutely fine.**

You can share your ideas through GitHub Discussions or open a feature request.

Want to implement something yourself? Fork the repository, make your changes, and submit a pull request.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

---

## Roadmap

Deadline Rush is an evolving project.

Future development will focus on expanding the gameplay experience, introducing more challenges, improving existing mechanics, and incorporating ideas from the community.

Have an idea that could make the game better? We'd love to hear it.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## A Note From the Creator

Deadline Rush began as a six-hour hackathon project.

What started as an attempt to turn the familiar chaos of student life into a game has grown into something I want to continue building, experimenting with, and improving.

I'm opening this project to contributions because I believe there is so much more that can be done with it.

Whether you want to introduce a completely new level, improve an existing minigame, suggest a funny student-life scenario, or help improve the overall experience, you're welcome to be part of the project.

You don't have to be an expert. You just need an idea and the willingness to build something.

**Let's make Deadline Rush better together.**
