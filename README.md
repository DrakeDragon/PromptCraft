# Promptcraft — Release Package

**Learn to talk to AI, from "I don't get it" to master-level prompt engineering.**

Promptcraft is a gamified, mobile-first web course. It teaches everyday people, including older and less tech-comfortable learners, what AI is, why it is useful, how to ask it for what they want, and how to use it for real life: cooking, home, paperwork, learning, planning, work, money, health visits, family and more. It finishes with advanced prompt engineering, a 30-question final exam and a certificate.

The entire app is **one self-contained file, `index.html`** (about 700 KB). It has no server, no accounts, no tracking and no external requests. Progress is saved on the learner's own device.

---

## Contents

1. What is in this package
2. Quick start and deployment
3. The big picture
4. How the course is organized
5. How a lesson works
6. Game systems
7. The app screens
8. Accessibility and ease of use
9. Full course catalog (every stage, tier, lesson and boss)
10. The Codex: cards, templates, idea vault, glossary
11. Final exam and certificate
12. Teaching approach and content rules
13. Technical reference
14. Testing and quality
15. Known limits and honest gaps
16. Ideas for what comes next

---

## 1. What is in this package

| Path | What it is |
|---|---|
| `index.html` | **The finished app.** Upload this one file and you are live. |
| `README.md` | This document. |
| `src/` | The readable source: `core.js`, `player.js`, `screens.js`, `style.css`, `template.html`, and `src/content/` (one file per tier, plus the idea vault, lesson extensions, sidetrack lessons, missions and course definitions). |
| `build.py` | Build script. Combines everything in `src/` into `index.html`. Run `python3 build.py`. |
| `tests/` | The automated test tools used to check the app (section 14). |

### Key numbers

| Measure | Count |
|---|---|
| Stages on the main journey | 6 |
| Optional sidetracks | 12 |
| Tiers (units) | 69 |
| Lessons | 315 |
| Boss fights (one ends every tier) | 69 |
| Playable units (lessons plus bosses) | 384 |
| Total interactive steps | 1,733 |
| Idea Vault prompts | 335 in 15 categories |
| Collectible prompt cards | 315 |
| Fill-in templates | 66 |
| Glossary terms | 176 |
| Badges | 99 (12 general, 69 tier badges, 18 for finishing each stage or sidetrack) |
| Ranks | 13, from Curious Newcomer to Prompt Master |
| Total XP on the main path | 13,560 |
| Final exam | 30 questions, 80% to pass |

---

## 2. Quick start and deployment

### Try it right now
Open `index.html` in any modern phone or desktop browser. It works offline once opened.

### Put it on GitHub Pages (free hosting)
1. Create a GitHub repository, for example `promptcraft`.
2. Upload `index.html` to the root of the repository. (You can upload the whole package, but only `index.html` is needed to run.)
3. In the repository, go to **Settings, then Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", choose the `main` branch and the `/ (root)` folder, and save.
5. After a minute or two your app is live at `https://YOUR-NAME.github.io/promptcraft/`.
6. On a phone, open that link, then use the browser's **Add to Home Screen** option so it opens like an app.

### Rebuild from source (only if you edit the content)
```
python3 build.py
```
Run it from the folder that contains `build.py` and `src/`. It writes a fresh `index.html` next to it.

### Where progress is saved
In the browser's `localStorage` on that device, under the key `promptcraft_v1`. Clearing site data, using a private window or switching browsers starts fresh. Nothing is sent anywhere. The learner can reset from the You screen.

---

## 3. The big picture

**The problem it solves.** Many people think AI is either confusing or not for them. Others have tried it, typed one vague question, got a vague answer and quit. Promptcraft closes that gap in three moves:

1. **Understand.** Plain-English explanations built around one idea: AI is like a library with someone inside who has read every book. You are not "programming" anything. You are asking a well-read helper a clear question.
2. **Practice.** Every concept is followed by short, hands-on challenges: pick, sort, build, spot the mistake, and write your own request, which the app checks.
3. **Use it for life.** After the core skill, learners walk through real everyday uses and optional sidetracks matched to their own life (work, job hunting, caregiving, health visits, money, hobbies, school, home).

**Who it is for.** Complete beginners, older adults, people who feel "bad with technology", people who have used AI a little and want better results, and people who want a practical path from beginner to advanced.

**Tone.** Warm, short sentences, everyday words, light humor, no jargon unless it is introduced and explained in the glossary. A friendly guide character speaks the lessons.

---

## 4. How the course is organized

### The main journey: 6 stages, taken in order
Everyone walks this path from A to Z. Each stage unlocks only after the previous stage's final boss is beaten, so nobody is jumping around. Inside a stage, tiers are also in order, and a tier's boss fight unlocks the next tier.

| Stage | Name | Tiers | Lessons | What it does |
|---|---|---|---|---|
| 1 | **Start Here** | 4 | 19 | AI for absolute beginners |
| 2 | **Prompt Craft** | 5 | 26 | Ask clearly, get what you want |
| 3 | **AI in Daily Life** | 5 | 24 | Cooking, home, answers, words, learning |
| 4 | **Think, Plan & Build** | 5 | 25 | Brainstorm, set goals, make it real |
| 5 | **Automate & Agents** | 6 | 21 | Let AI do the repeat work |
| 6 | **Master Class** | 6 | 32 | Advanced prompt engineering + final exam |

### The sidetracks: 12 optional courses
Not everyone works. Not everyone has kids, pets or a loved one to look after. So the life-specific material is **optional**. Sidetracks unlock after Stage 2 (Prompt Craft), when a learner has the core skill. They can be taken in any order, any number of them, or skipped entirely. They do not affect ranks, XP thresholds or the final exam, so skipping a sidetrack never holds anyone back. Each ends in a **Real-Life Mission** capstone lesson.

| Sidetrack | Tiers | Lessons | Who it suits |
|---|---|---|---|
| **At Work** | 3 | 13 | Everyday tasks, emails, meetings |
| **Job Hunt & Career Change** | 4 | 18 | Résumés, interviews, new direction |
| **Customer-Facing & Hourly Work** | 3 | 13 | Stores, restaurants, service jobs |
| **Side Hustle & Small Business** | 4 | 19 | Ideas, customers, marketing |
| **Writers & Creators** | 3 | 14 | Stories, books, posts, art ideas |
| **Family, Kids & Pets** | 3 | 13 | Kids, grandkids, pets, family life |
| **Caring for a Loved One** | 3 | 13 | Caregivers and their helpers |
| **Health & Wellbeing** | 3 | 13 | Doctor visits, habits, sleep, stress |
| **Money & Shopping** | 3 | 13 | Budgets, bills, deals, scams |
| **Travel, Hobbies & Free Time** | 3 | 13 | Trips, hobbies, retirement fun |
| **School & Teaching** | 3 | 13 | Students, parents, teachers, tutors |
| **Home Projects & Garden** | 3 | 13 | Fix-it, DIY, yard, decorating |

### Explorer mode
A switch on the You screen unlocks everything at once. It is for people who already know what they want, for testing and for trainers walking others through.

### How a tier is built
Every tier is a unit of 3 to 6 lessons that ends in a **boss fight**: a mixed review of the whole tier, with a funny villain, to prove the skills stuck. Winning a boss earns a tier badge and bonus XP and opens the next tier.

---

## 5. How a lesson works

A lesson is a short run of **steps** (usually 5 to 8), about 3 to 6 minutes. The guide character introduces the idea, and the learner moves through the steps one at a time, with a progress bar along the top.

### Step types (1,733 steps across the app)

| Step | What the learner does |
|---|---|
| **Teach** (613) | Reads a short explanation. Often includes a copyable example prompt box (tap Copy and paste into any AI app), a callout, or a before/after. |
| **Quiz** (362) | One question, tap the best answer. A short reason explains why. |
| **Multi-select** (109) | "Pick all that apply" questions. |
| **Sort** (125) | Put items into two buckets, for example "clear ask" or "vague ask". |
| **Match** (83) | Pair terms with meanings. |
| **Compare** (40) | See a weak prompt next to a strong one and learn what changed. |
| **Spot the mistake** (24) | Find what is wrong in a flawed prompt. |
| **Build** (48) | Tap prompt pieces in the right order to assemble a strong request. |
| **Write** (329) | Type their own prompt for a given situation. The app checks it against a checklist (below) and shows what is present or missing, with tips. |

### The Write checker
Writing is the heart of the course, so it gets its own checker. It runs entirely on the device (no AI needed) and looks for signs of a good prompt: a clear task, background, who it is for, a role, a format, limits, a tone, an example, steps, an invitation to flag uncertainty, letting the AI ask questions first, a stated goal, clean separation of pasted text, and specific numbers. Each challenge requires a few of these. Learners see a friendly checklist with ticks and tips, plus model answers at three quality levels (weak, okay, strong).

### Hearts, requeue and stars
- Learners have **5 hearts** per lesson and **3 in a boss fight**. A wrong answer costs a heart. The final exam and Review Arena have no hearts.
- A missed step comes back at the end so the learner gets a second chance to get it right.
- Finishing earns **1 to 3 stars** based on mistakes. Three stars is "flawless".
- Run out of hearts and the lesson can be retried. Nothing is ever lost.

### Rewards at the end of a lesson
XP, stars, a new **card** (the lesson's takeaway in one sentence plus a model prompt) and sometimes a **template** to keep.

---

## 6. Game systems

### XP
- 20 XP for finishing a lesson, plus 10 XP for each challenge answered correctly the first time, plus 15 XP for a perfect run.
- Boss fights add a 40 XP bonus.
- Total XP across the main path is **13,560**.

### Ranks (13)
Ranks follow the main path's XP. Sidetrack XP is a bonus on top and never required.

| # | Rank | XP needed |
|---|---|---|
| 1 | Curious Newcomer | 0 |
| 2 | Chat Starter | 665 |
| 3 | Prompt Apprentice | 1,506 |
| 4 | Clear Communicator | 2,430 |
| 5 | Everyday Operator | 3,412 |
| 6 | Voice Shaper | 4,440 |
| 7 | Pattern Spotter | 5,506 |
| 8 | Logic Weaver | 6,604 |
| 9 | Truth Checker | 7,731 |
| 10 | Framework Builder | 8,884 |
| 11 | Power Prompter | 10,060 |
| 12 | Workflow Architect | 11,258 |
| 13 | Prompt Master | 12,475 |

Rank-ups show a celebration screen.

### Daily streak
Learning on consecutive days builds a streak. Streak badges unlock at 3 and 7 days. A missed day resets it.

### Badges (99)
- **12 general badges:** First Words (first lesson), On a Roll (3-day streak), Unstoppable (7-day streak), Flawless (a 3-star lesson), Perfectionist (10 three-star lessons), Ten Down (10 lessons), Scholar (30 lessons), Lab Rat (10 Lab analyses), Sharp Memory (5 reviews), 1,000 XP, 5,000 XP, and Master of Prompt Craft (pass the final exam).
- **One "Tier Cleared" badge for each of the 69 tiers.**
- **One badge for completing each of the 6 stages and 12 sidetracks (18).**

### Review Arena
Questions the learner missed are saved. The Review screen replays them in a quick round so weak spots get stronger. Finishing reviews earns the Sharp Memory badge.

### Prompt Lab
A free-play workbench. The learner types any prompt and the same checker used in the lessons scores it and explains what to add. It is a safe place to experiment with no hearts and no penalties.

### Sound
Short sound effects for right, wrong, level-up and finishing. They can be switched off on the You screen.

---

## 7. The app screens

The bottom bar has five tabs.

| Tab | What is there |
|---|---|
| **Learn** | The map of the whole course. Shows the main journey (6 stages, in order, with progress) and the optional sidetracks. Tapping a stage opens its tiers. |
| **Lab** | The Prompt Lab free-play checker. |
| **Codex** | The learner's keepsake library with four tabs: Ideas, Cards, Templates, Terms (section 10). |
| **Review** | The Review Arena for missed questions, and entry to the final exam when the main path is done. |
| **You** | Name, rank and progress, streak, badges, XP, settings (read aloud, bigger text, sound, Explorer mode), final exam result, certificate, and reset. |

### The course screen
Shows the stage's name and a header like "Stage 3 of 6" or "Sidetrack · optional", its tiers as cards (icon, name, subtitle, lesson dots, boss status), and which are locked. Sidetrack cards have a dashed border so they look different from the main path at a glance.

---

## 8. Accessibility and ease of use

Built for people who are not confident with technology.

- **Read aloud.** A button on each teaching screen reads it out using the phone's built-in voice. (Voice quality depends on the device.)
- **Bigger text.** One switch enlarges lesson text, questions and answer choices.
- **Large tap targets** and one clear action per screen.
- **No sign-up, no ads, no tracking, no network.**
- **Short steps.** One idea at a time; no walls of text.
- **Forgiving.** Mistakes come back for a second try, hearts reset per lesson, and explanations are kind.
- **Plain words.** Jargon is explained when it first appears and collected in the Terms glossary.
- **Works offline** once the file is loaded.
- **Phone-first layout** that also works on tablets and desktops.

---

## 9. Full course catalog

Below is every stage, sidetrack, tier, lesson and boss in the app, in the order a learner meets them. For each tier you see its subtitle and description, then each lesson (with its one-line hook and step count), the **card** earned, any **template** earned, and the boss fight.


## The main journey


### Stage 1: Start Here
*AI for absolute beginners*  
No experience needed. Learn what AI is, how to open it, how to talk to it, and your very first wins — at your own pace.  
**4 tiers, 19 lessons, 4 boss fights.**


#### Tier 13: Getting Set Up
*Open it, type, talk, snap a photo*. Which app to pick, how to open it, how to type or speak to it, how to show it a photo, and how to keep your private things private.

- **Which AI App Should I Use?** (5 steps): There are several. Here is how to pick without stress. (card: *Pick One, Start Free*)
- **Opening It and Typing** (6 steps): From the little icon to your first message. (card: *Just Type It*)
- **Talk to It and Show It Things** (5 steps): You are not limited to typing. (card: *Talk and Show*)
- **Your Chats and Your Privacy** (5 steps): Where your conversations go, and what to keep out. (card: *Postcard Rule*)
- **Your First Real Chat** (5 steps): Put it all together, step by step. (card: *Ask, Read, Steer*)
- **BOSS: The Tech Troll** (6 steps): a mixed review of the whole tier.

#### Tier 1: Meet the Machine
*What AI chat really is*. Start at absolute zero. Learn what you are talking to, what it is good at, where it slips, and how to stay safe.

- **What Is an AI Chatbot?** (8 steps): Not magic, not a person. Here is what it actually is. (card: *The Prompt Loop*)
- **Your First Conversation** (7 steps): Open the app, type, send. Here is what to expect. (card: *Say What You Need*)
- **What AI Is Great At (and Not)** (5 steps): Know where to lean on it and where to be careful. (card: *Know Its Lane*)
- **When AI Makes Things Up** (6 steps): The most important warning in this whole course. (card: *Trust, Then Verify*)
- **Keep Private Things Private** (5 steps): Smart habits for staying safe while you use AI. (card: *Placeholders Protect You*)
- **BOSS: The Static Gremlin** (8 steps): a mixed review of the whole tier.

#### Tier 69: Worries, Myths & Truths
*Honest answers to common doubts*. "I am too old." "I do not need it." "It will take my job." "Is it safe?" Honest, calm answers — so you can decide for yourself.

- **"I Do Not Need It"** (4 steps): And "I am too old." (card: *Your Choice*)
- **"Will It Take My Job?"** (4 steps): A calm look. (card: *Learn the Tool*)
- **"Is It Safe? Is It Private?"** (4 steps): Simple protections. (card: *Postcard Rule*)
- **"Is Using AI Cheating?"** (4 steps): Honest use. (card: *Honest Help*)
- **BOSS: The Doubt Dragon's Cousin** (6 steps): a mixed review of the whole tier.

#### Tier 14: First Wins
*See what AI can do for you*. Your very own "someone who has read every book." Try quick wins in daily life: questions, cooking, writing, explaining, and ideas.

- **A Library With a Helper** (4 steps): Why people say it is like having someone who has read every book. (card: *The Well-Read Helper*)
- **Ask Anything, Plainly** (4 steps): Explaining, answering, and simplifying. (card: *Explain It Simply*)
- **Dinner, Gifts and Plans** (5 steps): Everyday wins that feel like magic. (card: *Say What You Have*)
- **Words: Write, Rewrite, Shrink** (4 steps): The thing AI does best. (card: *Write, Rewrite, Shrink*)
- **Ideas on Demand** (5 steps): Bounce thoughts off a patient partner. (card: *Ask, Pick, Go Deeper*)
- **BOSS: The Doubt Dragon** (6 steps): a mixed review of the whole tier.

### Stage 2: Prompt Craft
*Ask clearly, get what you want*  
The core skill: saying what you want so the AI gets it right. Clear requests, tone, examples, and steering a conversation.  
**5 tiers, 26 lessons, 5 boss fights.**


#### Tier 2: Say What You Want
*Clear prompts, from the ground up*. The most important skill in the whole course: saying exactly what you want, in a way the AI can act on.

- **Vague In, Vague Out** (6 steps): Why fuzzy requests get fuzzy answers. (card: *The Stranger Test*)
- **Say the Task Clearly** (7 steps): Start with an action word. Ask for one thing at a time. (card: *Verb First*)
- **Give It Context** (7 steps): Tell the AI who you are and what is going on. (card: *Add Context*)
- **Ask for the Shape** (7 steps): Tell the AI how the answer should look. (card: *Shape the Answer*)
- **The Starter Recipe** (6 steps): Put it together: Task + Context + Format. (card: *The Starter Recipe*; template: *Starter Recipe Template*)
- **BOSS: The Fog Monster** (8 steps): a mixed review of the whole tier.

#### Tier 3: The Everyday Toolkit
*AI for real daily tasks*. Put your new skills to work: messages, summaries, plans, decisions, learning, and job help — with ready-to-use templates.

- **Messages & Emails** (6 steps): Write what you mean, in the tone you want. (card: *Name the Tone*; template: *Message Writer*)
- **Summarize & Simplify** (6 steps): Turn long and confusing into short and clear. (card: *Fence Your Text*; template: *Plain-English Summarizer*)
- **Plan Anything** (6 steps): Schedules, trips, meals, budgets, to-dos. (card: *Limits Make Plans Real*; template: *Plan Builder*)
- **Decide & Compare** (6 steps): Weigh options without getting lost. (card: *Priorities Drive Decisions*; template: *Decision Helper*)
- **Learn Anything (Tutor Mode)** (6 steps): Turn AI into a patient teacher. (card: *Tutor Mode*; template: *Personal Tutor*)
- **Job & Career Help** (6 steps): Résumés, cover letters, and interview practice. (card: *Interview Me*; template: *Strengths Interview*)
- **BOSS: The Monday Pile-Up** (7 steps): a mixed review of the whole tier.

#### Tier 4: Conversation Skills
*Steer, refine, and fix*. Great results come from the back-and-forth. Learn to steer the AI, correct it, and know when to start fresh.

- **Steer, Don't Restart** (6 steps): Small follow-ups beat starting over. (card: *Keep This, Change That*)
- **Let the AI Ask You** (6 steps): Flip the script: have it interview you first. (card: *Ask Me First*; template: *Interview-Me Starter*)
- **When It Gets It Wrong** (6 steps): How to correct the AI without a fight. (card: *Correct With Specifics*)
- **Memory & Fresh Starts** (6 steps): The AI can only see so much at once. (card: *Carry Over, Start Fresh*)
- **Three Drafts, One Winner** (6 steps): Ask for options, then mix the best parts. (card: *Ask for Options*; template: *Options Generator*)
- **BOSS: The Rambling Loop** (7 steps): a mixed review of the whole tier.

#### Tier 5: Roles, Voices & Audiences
*Who is talking — and to whom*. Change who the AI acts as, who it writes for, and how it sounds — including how to make it sound like you.

- **Give the AI a Job** (6 steps): Role prompts focus the answer. (card: *Give It a Role*; template: *Role Starter*)
- **Know Your Audience** (6 steps): Who it is for changes everything. (card: *Name the Reader*)
- **The Tone & Style Dial** (6 steps): Warm, firm, funny, formal — on demand. (card: *Turn the Tone Dial*)
- **Write in Your Own Voice** (6 steps): Teach the AI how you sound. (card: *Show Your Voice*; template: *Voice Matcher*)
- **See It From Another Side** (6 steps): Use roles to test ideas and practice conversations. (card: *Practice With Roles*)
- **BOSS: The Shapeshifter** (7 steps): a mixed review of the whole tier.

#### Tier 6: Show, Don't Just Tell
*Examples, rules and structure*. Descriptions are good. Examples are better. Learn to show the AI what you want, set guardrails, and lock in a layout.

- **Show an Example** (7 steps): One sample can beat a paragraph of instructions. (card: *Show One Example*; template: *Few-Shot Template*)
- **Rules & Guardrails** (6 steps): Tell the AI what to do — and what not to do. (card: *Guardrails*)
- **Fence Your Material** (6 steps): Separate your instructions from your pasted text. (card: *Fence It Off*)
- **Structured Answers** (6 steps): Get the same shape every time. (card: *Ask for a Layout*; template: *Structured Answer*)
- **Combine Everything** (5 steps): Examples + rules + fences + structure in one prompt. (card: *Stack the Layers*; template: *Layered Prompt*)
- **BOSS: The Format Phantom** (7 steps): a mixed review of the whole tier.

### Stage 3: AI in Daily Life
*Cooking, home, answers, words, learning*  
The everyday things everyone does: dinner, decorating, understanding paperwork, writing messages, and teaching yourself anything.  
**5 tiers, 24 lessons, 5 boss fights.**


#### Tier 15: Kitchen & Food
*Cook anything, plan any meal*. Dinner from what is in your fridge, meals that fit your diet and budget, a full week of food, step-by-step cooking help, and hosting without stress.

- **What Is in My Fridge?** (6 steps): Turn odds and ends into dinner. (card: *Fridge Request*)
- **Make It Fit You** (5 steps): Diets, allergies, budgets and skill level. (card: *Fit the Plate*)
- **Plan the Whole Week** (5 steps): Meals and a shopping list in one go. (card: *Plan + List*)
- **Cook It Step by Step** (5 steps): Recipes, swaps, scaling and rescue. (card: *Cooking Rescue*)
- **Hosting Without Stress** (5 steps): Menus, timing and make-ahead plans. (card: *Work Backward*)
- **BOSS: The Hungry Hydra** (6 steps): a mixed review of the whole tier.

#### Tier 16: Home, Holidays & Decorating
*Tree, table, tidy, party*. Decorate a tree, set a holiday table, tidy a room, plan a party, and get a checklist for almost any home task.

- **Decorate Anything** (5 steps): Step-by-step plans for trees, rooms and tables. (card: *Decorate by Plan*)
- **Tidy, Clean, Organize** (5 steps): Feel in control of the mess. (card: *Tiny Steps*)
- **Holiday Tables and Parties** (4 steps): Themes, ideas, and a budget. (card: *Theme + Checklist*)
- **Fix It and Grow It** (4 steps): Small repairs and gardens. (card: *Try Safe, Call Pros*)
- **BOSS: The Clutter Cyclone** (6 steps): a mixed review of the whole tier.

#### Tier 17: Answers & Paperwork
*Understand anything confusing*. Turn confusing letters, forms, bills and jargon into plain words, and learn what to ask next.

- **Say It in Plain Words** (5 steps): Make any confusing text understandable. (card: *Plain Words*)
- **What Should I Do Next?** (4 steps): From understanding to action. (card: *Understand, Then Act*)
- **Quick Everyday Answers** (4 steps): Questions you used to type into a search box. (card: *Ask Like a Person*)
- **Official Letters** (4 steps): Bank, government and insurance mail. (card: *Official Letter*)
- **Forms Without Fear** (4 steps): Fill them out step by step. (card: *Form Walkthrough*)
- **BOSS: The Jargon Giant** (6 steps): a mixed review of the whole tier.

#### Tier 18: Words for Every Occasion
*Cards, letters, messages, toasts*. Write kind messages, tough notes, thank-yous, toasts and emails in your own voice — and never stare at a blank page again.

- **Never Face a Blank Page** (5 steps): Get a first draft in seconds. (card: *Draft, Then Edit*)
- **Sound Like You** (4 steps): Teach the AI your voice. (card: *Keep Your Voice*)
- **Hard Messages** (4 steps): Say difficult things kindly. (card: *Three Versions*)
- **Toasts, Speeches & Introductions** (3 steps): Say a few words with confidence. (card: *Toast Recipe*)
- **Sorry, Thanks and Condolences** (4 steps): The hardest cards to write. (card: *Simple and Sincere*)
- **BOSS: The Blank Page Ghost** (6 steps): a mixed review of the whole tier.

#### Tier 19: Learn Anything
*Your own patient tutor*. Ask AI to teach you any topic step by step, quiz you, explain at your level, and build a small study plan.

- **A Tutor in Your Pocket** (4 steps): Learn at your own pace. (card: *Your Tutor*)
- **Quiz Me** (4 steps): Remember what you learn. (card: *Quiz Me*)
- **Make a Study Plan** (4 steps): Small steps, real progress. (card: *Goal + Time*)
- **Learn a Hands-On Skill** (3 steps): Fix, cook, make, play. (card: *First Session*)
- **Learn From Your Own Materials** (3 steps): Books, manuals, notes. (card: *Learn From Text*)
- **BOSS: The Forgetting Fog** (6 steps): a mixed review of the whole tier.

### Stage 4: Think, Plan & Build
*Brainstorm, set goals, make it real*  
Use AI as a thinking partner: bounce ideas, turn dreams into plans, make decisions, design your own course, and finish projects.  
**5 tiers, 25 lessons, 5 boss fights.**


#### Tier 20: Your Brainstorming Partner
*Bounce ideas off a patient helper*. Get unstuck, generate lots of ideas, test them, and shape the best one into something real.

- **Lots of Ideas, Fast** (4 steps): Quantity first, picking later. (card: *List, Then Pick*)
- **Pick One and Dig Deeper** (4 steps): From a list to a plan. (card: *Dig Deeper*)
- **Test Your Idea** (4 steps): Find the holes early. (card: *Friendly Critic*)
- **Names, Gifts and Themes** (3 steps): The everyday brainstorms. (card: *Group the Ideas*)
- **Combine and Twist** (3 steps): Make ideas stronger. (card: *What If*)
- **BOSS: The Blank Mind Blob** (6 steps): a mixed review of the whole tier.

#### Tier 21: Goals & Plans
*Turn "someday" into a schedule*. Turn dreams into clear goals, break them into milestones, build a weekly plan, and adjust when life happens.

- **Make a Goal Clear** (4 steps): From vague wish to finish line. (card: *Clear Goal*)
- **Break It Into Milestones** (4 steps): Big goals, small steps. (card: *Milestones*)
- **A Weekly Plan That Fits** (4 steps): Plans that survive real life. (card: *Plan That Fits*)
- **Habits That Stick** (3 steps): Make it automatic. (card: *Habit Stack*)
- **Check In and Celebrate** (3 steps): Review keeps you going. (card: *Weekly Check-In*)
- **BOSS: The Someday Specter** (6 steps): a mixed review of the whole tier.

#### Tier 22: Decisions & Life Changes
*Think it through with a calm helper*. Weigh choices, see trade-offs, prepare for big changes, and talk things through — while you stay the decision-maker.

- **Weigh a Choice** (4 steps): Pros, cons, and what matters most. (card: *Think It Through*)
- **Big Changes** (4 steps): Moving, retiring, new routines. (card: *Plan a Change*)
- **Talk It Through** (3 steps): A patient listener. (card: *Thinking Partner*)
- **Big Purchases and Choices** (3 steps): Think before you commit. (card: *Decision Worksheet*)
- **Say No, Set Boundaries** (3 steps): Kind and clear. (card: *Kind No*)
- **BOSS: The Fork in the Road** (6 steps): a mixed review of the whole tier.

#### Tier 23: Build Your Own Course
*Teach yourself, or teach others*. Design a course for anything you want to learn, or turn what you know into lessons for someone else.

- **Design a Course for Yourself** (4 steps): Ask for a curriculum. (card: *Your Course*)
- **Turn What You Know into a Lesson** (4 steps): You are an expert at something. (card: *Interview Me*)
- **Make It Stick** (4 steps): Exercises, quizzes, and a final project. (card: *Practice + Project*)
- **Teach a Group** (3 steps): From one to many. (card: *Class Plan*)
- **Make the Handout** (3 steps): A one-pager they keep. (card: *Handout*)
- **BOSS: The Overwhelm Octopus** (6 steps): a mixed review of the whole tier.

#### Tier 24: Projects: Idea to Reality
*Start, plan, and finish*. Pick a project, plan it, work through it in small steps, and finish what you start with a helper beside you.

- **Define the Project** (3 steps): What does done look like? (card: *Define Done*)
- **Plan the Steps** (3 steps): From idea to checklist. (card: *Steps + Time*)
- **Keep It Moving** (4 steps): Stuck? Ask for the next action. (card: *Next Action*)
- **Everyday Projects** (3 steps): Memory books, parties, repairs. (card: *Small Project*)
- **Finish Line** (3 steps): Cross it and celebrate. (card: *Finish Checklist*)
- **BOSS: The Unfinished Pile** (6 steps): a mixed review of the whole tier.

### Stage 5: Automate & Agents
*Let AI do the repeat work*  
Reusable helpers, routines, automations and AI agents — safely. Build a personal AI team that handles the repeat work.  
**6 tiers, 21 lessons, 6 boss fights.**


#### Tier 25: Reusable Helpers
*Ask once, reuse forever*. Save the prompts that work, turn them into fill-in-the-blank templates, and set up the AI so it already knows how you like things.

- **Save What Works** (5 steps): Stop retyping the same request. (card: *Save It*)
- **Fill-in-the-Blank Templates** (5 steps): Swap the brackets, get a great result. (card: *Blanks in Brackets*)
- **Teach the AI About You** (4 steps): Say it once and skip repeating it. (card: *About Me Note*)
- **Your Helper Library** (5 steps): Name them, find them, use them. (card: *Name and Improve*)
- **BOSS: The Copy-Paste Crab** (6 steps): a mixed review of the whole tier.

#### Tier 26: Routines on Autopilot
*Daily and weekly helpers*. Build a morning brief, a Sunday planning ritual, a quick message and mail sorter, and a gentle evening wrap-up with AI doing the thinking.

- **The 5-Minute Morning Brief** (4 steps): Start the day knowing what matters. (card: *Morning Brief*)
- **The Sunday Planner** (4 steps): One weekly sit-down, calm all week. (card: *Sunday Plan*)
- **Triage Messages and Mail** (4 steps): Sort the pile in two minutes. (card: *Triage*)
- **Evening Wrap-Up** (4 steps): End the day lighter. (card: *Wrap-Up*)
- **BOSS: The Chaos Cloud** (6 steps): a mixed review of the whole tier.

#### Tier 27: Automation Basics
*Make things happen by themselves*. Understand triggers and actions, see everyday automations you already use, and learn how AI plugs in to make them smarter.

- **What Is Automation?** (5 steps): You already use it. (card: *Trigger and Action*)
- **Everyday Automations You Can Build** (4 steps): Start with what you have. (card: *Use What You Have*)
- **When AI Does a Step in the Middle** (4 steps): Words in, words out. (card: *AI in the Middle*)
- **BOSS: The Tangled Wires** (6 steps): a mixed review of the whole tier.

#### Tier 28: AI Agents Explained
*From chatting to doing*. Understand what an agent is, how it differs from a chatbot, what it can and cannot do, and how to give it a goal safely.

- **Chatbot vs Agent** (5 steps): Talking vs doing. (card: *Words vs Action*)
- **What Agents Are Good At** (4 steps): Research, sorting, and routine tasks. (card: *Safe Research Jobs*)
- **Give an Agent a Clear Goal** (4 steps): The same prompt skills, bigger. (card: *Five Parts*)
- **BOSS: The Runaway Robot** (6 steps): a mixed review of the whole tier.

#### Tier 29: Your Personal AI Team
*Different helpers for different jobs*. Give the AI different jobs — researcher, writer, editor, coach, checker — and chain them together so each one does what it does best.

- **Pick the Right Hat** (4 steps): One AI, many roles. (card: *Hat Time*)
- **Chain Your Team** (5 steps): One helper hands off to the next. (card: *Chain of Roles*)
- **The Checker Always Goes Last** (4 steps): Catch mistakes before they cost you. (card: *Checker Last*)
- **BOSS: The One-Person Band** (6 steps): a mixed review of the whole tier.

#### Tier 30: Safe Automation
*Stay in charge of your helpers*. Limit access, keep approval steps, protect privacy, avoid scams, test small, and always have an off switch.

- **Give the Least Access** (4 steps): Only what is needed. (card: *Least Access*)
- **Always Keep an Approval Step** (4 steps): You press the final button. (card: *Approval Step*)
- **Spot Scams and Fakes** (4 steps): Protect yourself and your family. (card: *Scam Check*)
- **Check, Fix, Switch Off** (4 steps): Audit and the kill switch. (card: *Audit + Off Switch*)
- **BOSS: The Rogue Autopilot** (6 steps): a mixed review of the whole tier.

### Stage 6: Master Class
*Advanced prompt engineering + final exam*  
Thinking step by step, checking truth, frameworks, power moves, building with AI, and the final exam for your certificate.  
**6 tiers, 32 lessons, 6 boss fights.**


#### Tier 7: Think Step by Step
*Plans, reasoning, and revision*. Big or tricky jobs go better in steps. Learn to break tasks down, plan first, show reasoning, set criteria, and revise.

- **Break Big Jobs Into Steps** (6 steps): Small tasks, strong answers. (card: *Chain It*; template: *Project Chain Starter*)
- **Plan First, Then Do** (6 steps): Ask for an outline before the full piece. (card: *Plan First*)
- **Show Your Work** (7 steps): Ask for the reasoning, not just the answer. (card: *Show Your Work*)
- **Checklists & Success Criteria** (6 steps): Tell the AI what "good" looks like. (card: *Success Checklist*; template: *Success Checklist*)
- **Draft, Critique, Revise** (6 steps): The loop that makes good writing great. (card: *Draft, Critique, Revise*; template: *Critique & Fix*)
- **BOSS: The Tangle** (7 steps): a mixed review of the whole tier.

#### Tier 8: Trust but Verify
*Accuracy, bias, limits and safety*. The skills that separate a smart AI user from a gullible one: checking facts, spotting bias, knowing the limits, and using AI responsibly.

- **Fact-Check Like a Pro** (6 steps): A simple routine for important answers. (card: *Ground It & Check It*; template: *Grounded Answer*)
- **Bias, Blind Spots & Balance** (6 steps): Spot slanted answers and ask for the other side. (card: *Ask for Both Sides*)
- **Know the Edges** (6 steps): What AI cannot do, so you do not get fooled. (card: *Know the Edges*)
- **Privacy, Safety & the Rules** (6 steps): Use AI in ways you will not regret. (card: *Safe Use*)
- **Using AI Honestly & Well** (6 steps): Stay in charge of your own skills and integrity. (card: *Stay In Charge*)
- **BOSS: The Confident Liar** (7 steps): a mixed review of the whole tier.

#### Tier 9: Frameworks & Templates
*Reusable prompt systems*. Stop starting from scratch. Learn a reliable blueprint, build fill-in templates, and create a personal prompt library and standing instructions.

- **The Blueprint** (6 steps): A five-part structure you can use anywhere. (card: *The Blueprint*; template: *The Blueprint*)
- **Templates With Blanks** (6 steps): Write it once, reuse it forever. (card: *Make It Reusable*; template: *Universal Message Template*)
- **Build Your Prompt Library** (6 steps): Save your best prompts so you never start from zero. (card: *Build a Library*)
- **Standing Instructions** (6 steps): Tell the AI your preferences once. (card: *Standing Instructions*; template: *Standing Instructions Starter*)
- **Projects, Files & Memory** (6 steps): Keep related work together and grounded. (card: *Files & Projects*)
- **BOSS: The Blank Page Beast** (7 steps): a mixed review of the whole tier.

#### Tier 10: Power Moves
*Advanced techniques that feel like cheating*. Let the AI write your prompts, reverse-engineer great results, extract data, tackle long documents, and use images, voice and tools.

- **Let the AI Write Your Prompt** (6 steps): Meta-prompting: ask for help asking. (card: *Meta-Prompting*; template: *Prompt Improver*)
- **Reverse-Engineer Great Results** (5 steps): Show the output, get the recipe. (card: *Work Backwards*)
- **Many Angles** (6 steps): Options, debate, and cross-checking. (card: *Many Angles*; template: *Premortem*)
- **Extract, Sort & Transform** (6 steps): Turn messy text into clean data. (card: *Extract & Sort*; template: *Extractor*)
- **Long Documents & Research** (6 steps): Handle big material without getting lost. (card: *Long Documents*)
- **Images, Voice & Tools** (5 steps): Prompting beyond plain text. (card: *Beyond Text*)
- **BOSS: The Overthinker** (7 steps): a mixed review of the whole tier.

#### Tier 11: Build With AI
*Assistants, testing, safety and workflows*. Go from asking to building: write assistant instructions, test and debug prompts, guard against injection, and use AI in safe, repeatable workflows.

- **Write a Mini Assistant** (6 steps): Instructions that make an AI behave the same way every time. (card: *Assistant Instructions*; template: *Assistant Instructions*)
- **Test & Debug Your Prompts** (7 steps): Prompts are like recipes: taste, tweak, repeat. (card: *Test & Debug*; template: *Prompt Debugger*)
- **Injection & Safety** (6 steps): When pasted text tries to give the AI orders. (card: *Treat It as Data*)
- **Agents & Automation** (6 steps): Letting AI do steps for you — safely. (card: *Safe Automation*)
- **Spreadsheets & Simple Code** (5 steps): Get useful tools without being a programmer. (card: *Formulas & Tiny Scripts*)
- **Evaluate Like a Pro** (5 steps): Score outputs instead of guessing. (card: *Rubrics*; template: *Rubric Scorer*)
- **BOSS: The Glitch Dragon** (7 steps): a mixed review of the whole tier.

#### Tier 12: Prompt Master
*Capstone: design, fix, teach, lead*. Bring everything together. Design from scratch, repair broken prompts, teach others, and face the final exam to earn your certificate.

- **The Master's Mindset** (6 steps): The principles behind every technique. (card: *The Seven Principles*)
- **Design From Scratch** (6 steps): A full case study, start to finish. (card: *Design From Scratch*; template: *Weekly Customer Email*)
- **The Prompt Clinic** (7 steps): Diagnose and fix broken prompts. (card: *Prompt Clinic*)
- **Teach Someone Else** (5 steps): Mastery means you can explain it simply. (card: *Teach It Simply*)
- **Mastery & Staying Current** (5 steps): How to keep getting better. (card: *Keep Growing*)
- **BOSS: The Final Prompt** (7 steps): a mixed review of the whole tier.

## The sidetracks


### Sidetrack: At Work
*Everyday tasks, emails, meetings*  
For anyone who works for someone. Save time on emails, notes, reports and the tasks you repeat.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 31: Email & Messages
*Say it right, save time*. Write clear emails, polite follow-ups, firm-but-kind replies and quick messages without staring at the screen.

- **A Clear Work Email** (4 steps): Short, kind, and easy to act on. (card: *Clear Email*)
- **Follow-Ups and Firm Replies** (4 steps): Nudge without nagging. (card: *Nudge and Hold*)
- **Quick Messages and Replies** (4 steps): Texts, chat and notes. (card: *3 Replies*)
- **Tone Makeover** (4 steps): Same message, different feel. (card: *Tone Makeover*; template: *Tone Makeover Template*)
- **BOSS: The Inbox Kraken** (6 steps): a mixed review of the whole tier.

#### Tier 32: Meetings, Notes & Reports
*Agendas, minutes, summaries*. Plan meetings, turn rough notes into clean summaries with action items, and write short reports people actually read.

- **Agendas and Prep** (3 steps): Walk in ready. (card: *Agenda*)
- **Notes to Clean Summary** (4 steps): Turn messy notes into clear ones. (card: *Notes to Summary*)
- **Short Reports** (4 steps): One page people read. (card: *One-Page Update*)
- **The Meeting Follow-Up** (4 steps): Close the loop in 5 minutes. (card: *The Follow-Up*; template: *Meeting Follow-Up Template*)
- **BOSS: The Meeting Minotaur** (6 steps): a mixed review of the whole tier.

#### Tier 33: Everyday Work Tasks
*Checklists, how-tos, spreadsheets*. Turn what you know into checklists and step-by-step instructions, get help with spreadsheet formulas, and train new teammates faster.

- **Write Down How You Do It** (3 steps): Process and checklists. (card: *Interview Me*)
- **Spreadsheet Help in Plain Words** (3 steps): No formula fear. (card: *Describe It*)
- **Train a Teammate** (3 steps): Explain it kindly and clearly. (card: *Training Guide*)
- **A Checklist for Anything** (4 steps): Make a list you will actually use. (card: *The Checklist*; template: *Checklist Template*)
- **Mission: The Busy Monday** (5 steps): Three work tasks, one morning. (card: *Busy Monday*)
- **BOSS: The Paper Mountain** (6 steps): a mixed review of the whole tier.

### Sidetrack: Job Hunt & Career Change
*Résumés, interviews, new direction*  
Find your next job or a whole new path. Describe yourself, build a résumé, practice interviews.  
**4 tiers, 18 lessons, 4 boss fights.**


#### Tier 34: Describe Yourself
*Find the words for what you offer*. Many people find it hard to describe themselves. Let AI interview you and help find your strengths, skills and stories.

- **You Know More Than You Think** (4 steps): Let it interview you. (card: *Interview Me*)
- **Turn Experience into Skills** (4 steps): Name what you did. (card: *Duty to Skill*)
- **Your Short Story** (3 steps): Two sentences about you. (card: *Two Sentences*)
- **Your Strengths in Plain Words** (4 steps): Say what you are good at. (card: *Strengths List*; template: *Strengths Template*)
- **BOSS: The Blank Page Beast** (6 steps): a mixed review of the whole tier.

#### Tier 35: Résumé & Cover Letter
*Paper that opens doors*. Build a clear résumé from scratch, write strong bullet points, and write a cover letter in your own voice — then check it for honesty and typos.

- **Build a Résumé from Scratch** (4 steps): Start with a conversation. (card: *Build It Together*)
- **Strong Bullet Points** (4 steps): Action words, real results. (card: *Action Bullets*)
- **A Cover Letter in Your Voice** (3 steps): Short, warm, specific. (card: *Cover Letter*)
- **Final Check** (3 steps): Typos, truth and fit. (card: *Check and Fit*)
- **LinkedIn and Online Profile** (4 steps): A short, honest "About me". (card: *The About Me*; template: *About Me Template*)
- **BOSS: The Paper Dragon** (6 steps): a mixed review of the whole tier.

#### Tier 36: Interview Practice
*Practice until it feels easy*. Rehearse with a patient AI interviewer, build your STAR stories, and prepare answers to the questions everyone dreads.

- **Mock Interview** (3 steps): A safe place to practice. (card: *Mock Interview*)
- **Tell Me About a Time...** (4 steps): The STAR story. (card: *STAR*)
- **The Questions Everyone Dreads** (4 steps): Calm answers. (card: *Hard Questions*)
- **The Thank-You Note** (4 steps): Follow up after the interview. (card: *Thank-You Note*; template: *Thank-You Template*)
- **BOSS: The Nervous Interviewer** (6 steps): a mixed review of the whole tier.

#### Tier 37: Career Change Map
*Find a new direction*. Explore careers that fit what you like and do well, learn what each requires, and make a step-by-step map to get there.

- **Explore Options** (3 steps): See what could fit. (card: *Explore*)
- **Learn What It Takes** (4 steps): Training, pay and day-to-day. (card: *Reality Check*)
- **Your Pathway** (3 steps): A step-by-step map. (card: *Pathway*)
- **Compare Two Paths** (4 steps): Decide with a clear table. (card: *Path Table*; template: *Compare Paths Template*)
- **Mission: Your Next Chapter** (5 steps): Put your job search together. (card: *Next Chapter*)
- **BOSS: The Crossroads Sphinx** (6 steps): a mixed review of the whole tier.

### Sidetrack: Customer-Facing & Hourly Work
*Stores, restaurants, service jobs*  
Handle tough customers, write notices, learn new tasks fast, and plan your path up.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 38: Tough Customers
*Stay calm, stay kind, stay safe*. Practice with an AI customer, prepare calm scripts, and learn what to say when someone is upset or unfair.

- **Practice With a Pretend Customer** (3 steps): Safe practice, no stress. (card: *Role-Play*)
- **Calm Words** (4 steps): Scripts that work. (card: *Calm Formula*)
- **Know Your Limits and Stay Safe** (4 steps): When to get help. (card: *Safety First*)
- **After a Hard Shift** (4 steps): Reset your head. (card: *Shift Debrief*; template: *Debrief Template*)
- **BOSS: The Angry Shopper** (6 steps): a mixed review of the whole tier.

#### Tier 39: Learn New Tasks Fast
*Get good at the job quickly*. Turn confusing training into simple steps, make cheat sheets, practice scenarios, and ask your questions without feeling silly.

- **Explain It Simply** (3 steps): Understand any procedure. (card: *Plain Procedure*)
- **Cheat Sheets and Practice** (3 steps): Remember it under pressure. (card: *Cheat + Quiz*)
- **Plan Your Next Step** (3 steps): Grow where you are. (card: *Grow Where You Are*)
- **Product Know-How** (4 steps): Answer questions with confidence. (card: *Facts Card*; template: *Facts Card Template*)
- **BOSS: The Training Maze** (6 steps): a mixed review of the whole tier.

#### Tier 40: Signs, Notes & Handoffs
*Communicate clearly at work*. Write clear signs, shift handoff notes, and friendly scripts, and explain things to coworkers without confusion.

- **Clear Signs and Notices** (3 steps): Say it short. (card: *Clear Sign*)
- **Handoff Notes** (3 steps): So the next shift knows. (card: *Handoff*)
- **Explain It to a Coworker** (3 steps): Teach kindly. (card: *Teach Kindly*)
- **Training a New Person** (4 steps): Teach what you know. (card: *Training Guide*; template: *Training Guide Template*)
- **Mission: The Rough Rush** (5 steps): Stay calm and clear at work. (card: *Rough Rush*)
- **BOSS: The Lost Message** (6 steps): a mixed review of the whole tier.

### Sidetrack: Side Hustle & Small Business
*Ideas, customers, marketing*  
Test a business idea, name it, write your offers, answer customers, and keep organized.  
**4 tiers, 19 lessons, 4 boss fights.**


#### Tier 41: Test Your Idea
*Think it through before you spend*. Brainstorm small business ideas, figure out who would pay, test cheaply, and spot problems early.

- **Find Ideas That Fit You** (3 steps): Start with what you have. (card: *Ideas That Fit*)
- **Who Would Pay?** (3 steps): Customers first. (card: *Customer First*)
- **A Cheap Test** (3 steps): Try before you invest. (card: *Small Test*)
- **Find the Holes** (3 steps): Friendly pushback. (card: *Find Holes*)
- **Your First 10 Customers** (4 steps): Where they are and what to say. (card: *First 10*; template: *First Customers Template*)
- **BOSS: The Maybe Monster** (6 steps): a mixed review of the whole tier.

#### Tier 42: Name, Offer & Pricing
*Shape what you sell*. Choose a name, write a clear offer, think through pricing basics, and write the words for your page or flyer.

- **Pick a Name** (3 steps): Short and easy to spell. (card: *Name It*)
- **A Clear Offer** (3 steps): What do they get? (card: *Offer*)
- **Pricing Basics** (3 steps): Do not guess. (card: *Price It*)
- **Words for Your Page** (3 steps): Flyers and posts. (card: *Flyer Words*)
- **Your Welcome Message** (4 steps): Make a good first impression. (card: *Welcome Message*; template: *Welcome Template*)
- **BOSS: The Price Tag Phantom** (6 steps): a mixed review of the whole tier.

#### Tier 43: Customers & Marketing
*Get found without big spending*. Write posts, reply to customer questions, make a simple weekly marketing plan, and keep people coming back.

- **Posts That Sound Like You** (3 steps): Friendly, short, regular. (card: *Weekly Posts*)
- **Answer Customers** (3 steps): Fast, warm and clear. (card: *Reply Bank*)
- **A Simple Marketing Plan** (3 steps): Little and often. (card: *Plan*)
- **Reviews and Thank-Yous** (4 steps): Handle feedback with grace. (card: *Review Reply*; template: *Review Reply Template*)
- **BOSS: The Silent Shop** (6 steps): a mixed review of the whole tier.

#### Tier 44: Run It
*Stay organized and legal*. Keep simple records, write your policies, handle problems calmly, and know when to call a professional.

- **Simple Records** (3 steps): Money in, money out. (card: *Tracker*)
- **Policies and Problems** (3 steps): Be fair and clear. (card: *Policies*)
- **When to Call a Pro** (3 steps): Know your limits. (card: *Call a Pro*)
- **Your Weekly Check-In** (4 steps): Five minutes, every week. (card: *Weekly Check-In*; template: *Weekly Check-In Template*)
- **Mission: Launch Week** (5 steps): Open your side hustle. (card: *Launch Week*)
- **BOSS: The Paperwork Gremlin** (6 steps): a mixed review of the whole tier.

### Sidetrack: Writers & Creators
*Stories, books, posts, art ideas*  
Brainstorm, outline, draft and polish creative work — while keeping your own voice.  
**3 tiers, 14 lessons, 3 boss fights.**


#### Tier 45: Story Ideas & Outlines
*From spark to plan*. Brainstorm premises, build characters, outline a story or book, and keep your own voice in charge.

- **Find the Spark** (3 steps): Many ideas, then one you love. (card: *Premises*)
- **Characters You Care About** (3 steps): Wants, fears, flaws. (card: *Character Sheet*)
- **Outline the Story** (3 steps): A map, not a cage. (card: *Outline*)
- **Keep Your Voice** (3 steps): You are the author. (card: *Your Voice*)
- **Write Like You Talk** (4 steps): Find your voice. (card: *Voice Check*; template: *Voice Template*)
- **BOSS: The Blank Document** (6 steps): a mixed review of the whole tier.

#### Tier 46: Draft & Polish
*Write it, then make it shine*. Beat the blank page, get unstuck mid-scene, get honest feedback, and polish without losing your voice.

- **Unstick the Scene** (3 steps): When the words stop. (card: *Unstick*)
- **Honest Feedback** (3 steps): Be your own beta reader. (card: *Honest Editor*)
- **Polish Without Losing You** (3 steps): Light touches. (card: *Light Polish*)
- **Fix the Middle** (4 steps): Sagging scenes need help. (card: *Diagnose, Do Not Rewrite*; template: *Scene Doctor Template*)
- **BOSS: The Inner Critic** (6 steps): a mixed review of the whole tier.

#### Tier 47: Share Your Work
*Descriptions, posts and honesty*. Write blurbs and pitches, plan simple sharing, and understand honest use of AI in creative work.

- **Blurbs and Pitches** (3 steps): Make them curious. (card: *Blurb Beats*)
- **Sharing Plan** (3 steps): Little and steady. (card: *Share Plan*)
- **Be Honest About AI** (4 steps): Trust matters. (card: *Honest Use*)
- **Your Author Bio** (4 steps): A short, true bio. (card: *Author Bio*; template: *Bio Template*)
- **Mission: Finish and Share** (5 steps): Get your work out the door. (card: *Finish and Share*)
- **BOSS: The Doubtful Reader** (6 steps): a mixed review of the whole tier.

### Sidetrack: Family, Kids & Pets
*Kids, grandkids, pets, family life*  
Activities, stories, gift ideas, tough talks, pet questions and family traditions.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 48: Kids & Grandkids
*Stories, activities and answers*. Bedtime stories, rainy-day activities, homework help, and honest answers to "why?" — with safety in mind.

- **Stories and Games** (3 steps): Make magic in minutes. (card: *Story Request*)
- **Rainy-Day Fun** (3 steps): Activities with what you have. (card: *Rainy Day*)
- **Why? Why? Why?** (3 steps): Honest, simple answers. (card: *Kid Answers*)
- **Bedtime Story Maker** (4 steps): A new story every night. (card: *Bedtime Story*; template: *Bedtime Template*)
- **BOSS: The Why Whirlwind** (6 steps): a mixed review of the whole tier.

#### Tier 49: Family Life & Traditions
*Gifts, cards, talks and memories*. Gift ideas, heartfelt cards, hard talks, and preserving your family stories.

- **Gifts and Cards** (3 steps): Thoughtful, not stressful. (card: *Gift + Card*)
- **Hard Conversations** (3 steps): Plan the words. (card: *Practice Talk*)
- **Save the Family Stories** (3 steps): Memories worth keeping. (card: *Family Stories*)
- **Family Group Message** (4 steps): Plan without the chaos. (card: *Group Message*; template: *Group Message Template*)
- **BOSS: The Forgotten Moment** (6 steps): a mixed review of the whole tier.

#### Tier 50: Pet Helper
*Care questions and routines*. Understand pet behavior, plan care routines, prepare for the vet, and pick names — while leaving health decisions to your vet.

- **Understand Your Pet** (3 steps): Behavior questions. (card: *Behavior Help*)
- **Care Routines** (3 steps): Feed, walk, remember. (card: *Care Routine*)
- **Vet Visits and Names** (3 steps): Be ready and have fun. (card: *Vet Prep*)
- **Pet Care Schedule** (4 steps): A simple weekly plan. (card: *Pet Schedule*; template: *Pet Schedule Template*)
- **Mission: The Family Weekend** (5 steps): Plan fun for everyone. (card: *Family Weekend*)
- **BOSS: The Mystery Mess** (6 steps): a mixed review of the whole tier.

### Sidetrack: Caring for a Loved One
*Caregivers and their helpers*  
Organize appointments, understand paperwork, plan days, and look after yourself too.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 51: Organize the Care
*Schedules, lists and handoffs*. Turn a swirl of appointments, medicines and tasks into a calm plan — and share the load with others.

- **One Clear Plan** (3 steps): Get it out of your head. (card: *Brain Dump*)
- **Share the Load** (3 steps): Ask for help clearly. (card: *Specific Asks*)
- **Handoff Sheet** (3 steps): If someone else steps in. (card: *Handoff Sheet*)
- **The Daily Rhythm** (4 steps): A calm routine that works. (card: *Daily Rhythm*; template: *Daily Rhythm Template*)
- **BOSS: The Overloaded Calendar** (6 steps): a mixed review of the whole tier.

#### Tier 52: Understand the Paperwork
*Forms, bills and medical words*. Explain confusing medical and benefits paperwork in plain words, prepare questions for calls and visits, and keep records tidy.

- **Plain Words for Hard Papers** (3 steps): Medical and benefit letters. (card: *Plain Paperwork*)
- **Prepare for Calls and Visits** (3 steps): Walk in ready. (card: *Call Ready*)
- **Keep Records Tidy** (3 steps): Find it when you need it. (card: *Tidy Records*)
- **Questions for the Insurance Call** (4 steps): Walk in prepared. (card: *Call Prep*; template: *Call Prep Template*)
- **BOSS: The Paper Pile** (6 steps): a mixed review of the whole tier.

#### Tier 53: Care for You Too
*Rest, support and small breaks*. Caregivers burn out. Plan small breaks, find support, and talk through your own feelings — without guilt.

- **Small Breaks Count** (3 steps): Fit rest into real life. (card: *Tiny Breaks*)
- **Find Support** (3 steps): You are not alone. (card: *Find Support*)
- **Talk It Out** (3 steps): A listener at 2 a.m. (card: *Vent Mode*)
- **Ask for Help Kindly** (4 steps): Say what you need. (card: *Help Request*; template: *Ask for Help Template*)
- **Mission: A Full Week of Care** (5 steps): Plan it, share it, rest. (card: *Care Week*)
- **BOSS: The Empty Tank** (6 steps): a mixed review of the whole tier.

### Sidetrack: Health & Wellbeing
*Doctor visits, habits, sleep, stress*  
Prepare for appointments, understand words, build gentle habits. Always with your doctor, never instead of.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 54: Doctor Visits
*Prepare, understand, follow up*. Get ready for appointments, understand medical words, and make a clear list of questions. AI helps you prepare; your doctor decides.

- **Prepare for the Appointment** (3 steps): Say it clearly in the room. (card: *Doctor Summary*)
- **Understand the Words** (3 steps): Plain-language explanations. (card: *Plain Medical Words*)
- **After the Visit** (3 steps): Follow through. (card: *After the Visit*)
- **Track Your Symptoms for the Doctor** (4 steps): Clear notes help doctors. (card: *Symptom Log*; template: *Symptom Log Template*)
- **BOSS: The Rushed Appointment** (6 steps): a mixed review of the whole tier.

#### Tier 55: Gentle Habits
*Walking, eating, moving*. Build small, doable habits for movement and food. General ideas only — check anything new with your doctor first.

- **Start Small** (3 steps): Tiny habits that stick. (card: *Tiny Start*)
- **Easy Eating Ideas** (3 steps): Practical, not preachy. (card: *Swaps*)
- **Sleep and Stress** (3 steps): Wind down. (card: *Wind Down*)
- **Walking Plan** (4 steps): Small steps, big change. (card: *Walking Plan*; template: *Walking Plan Template*)
- **BOSS: The Couch Dragon** (6 steps): a mixed review of the whole tier.

#### Tier 56: Mind & Mood
*Calm, focus and kindness to yourself*. Simple calming tools, a place to untangle thoughts, and clear guidance on when to reach a real person.

- **Calm in 3 Minutes** (3 steps): Simple tools. (card: *3-Minute Calm*)
- **Untangle a Worry** (3 steps): Write it out. (card: *Sort the Worry*)
- **When to Reach a Real Person** (3 steps): Know the line. (card: *Reach Out*)
- **Gratitude and Reset** (4 steps): A kind end to the day. (card: *Evening Reset*; template: *Evening Reset Template*)
- **Mission: A Calmer Week** (5 steps): Small habits, gently. (card: *Calmer Week*)
- **BOSS: The Midnight Worry** (6 steps): a mixed review of the whole tier.

### Sidetrack: Money & Shopping
*Budgets, bills, deals, scams*  
Make a simple budget, understand bills, compare buys, and spot scams.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 57: Budget & Bills
*See where it goes*. Make a simple budget, understand bills, find savings, and prepare for calls. General education only — not financial advice.

- **A Simple Budget** (3 steps): Plain and doable. (card: *Budget Chat*)
- **Understand a Bill** (3 steps): No more mystery charges. (card: *Explain My Bill*)
- **Spend Less, Gently** (3 steps): Small wins first. (card: *Quiet Leaks*)
- **Cut One Bill** (4 steps): Trim without pain. (card: *Trim One Bill*; template: *Trim Template*)
- **BOSS: The Mystery Charge** (6 steps): a mixed review of the whole tier.

#### Tier 58: Smart Shopping
*Compare, decide, return*. Compare products, make a short list of questions, read reviews carefully, and avoid regret.

- **Compare Options** (3 steps): Side by side. (card: *Compare*)
- **What to Ask Before You Buy** (3 steps): Prevent regret. (card: *Before You Buy*)
- **Gifts and Deals** (3 steps): Save time and money. (card: *Gifts + Deals*)
- **Review Reading** (4 steps): Spot fake reviews. (card: *Review Reader*; template: *Review Reader Template*)
- **BOSS: The Endless Tabs** (6 steps): a mixed review of the whole tier.

#### Tier 59: Scams & Safety
*Spot the trick*. Learn the common scams, check suspicious messages, protect your accounts, and teach your family.

- **Common Scams** (4 steps): Know the patterns. (card: *Scam Patterns*)
- **Protect Your Accounts** (3 steps): Simple strong habits. (card: *Account Safety*)
- **Teach Your Family** (3 steps): Be the safety net. (card: *Family Sheet*)
- **Scam Drill** (4 steps): Practice saying no. (card: *Scam Drill*; template: *Scam Drill Template*)
- **Mission: Money Week** (5 steps): Budget, bills and safety. (card: *Money Week*)
- **BOSS: The Smooth Talker** (6 steps): a mixed review of the whole tier.

### Sidetrack: Travel, Hobbies & Free Time
*Trips, hobbies, retirement fun*  
Plan trips, find hobbies, learn a language, and fill free time with things you enjoy.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 60: Plan a Trip
*From idea to itinerary*. Choose where to go, build a day-by-day plan, pack smart, and prepare for the unexpected.

- **Where to Go** (3 steps): Match the trip to you. (card: *Where To*)
- **The Itinerary** (3 steps): A plan that is not packed. (card: *Gentle Itinerary*)
- **Pack and Prepare** (3 steps): Do not forget a thing. (card: *Pack + Prepare*)
- **Day Trip Planner** (4 steps): One day, done well. (card: *Day Trip*; template: *Day Trip Template*)
- **BOSS: The Overpacked Suitcase** (6 steps): a mixed review of the whole tier.

#### Tier 61: Hobbies & New Interests
*Find something you love*. Discover hobbies, start one cheaply, learn the basics, and find people who share it.

- **Find a Hobby** (3 steps): Match your life. (card: *Find a Hobby*)
- **Start Cheap, Learn Fast** (3 steps): The first week. (card: *Cheap Start*)
- **Find Your People** (3 steps): Hobbies are better together. (card: *Find Groups*)
- **Weekend Project Ideas** (4 steps): Fill a free Saturday. (card: *Weekend Ideas*; template: *Weekend Ideas Template*)
- **BOSS: The Bored Afternoon** (6 steps): a mixed review of the whole tier.

#### Tier 62: Languages & Culture
*Speak, read, explore*. Practice a language with a patient partner, translate with care, and learn about places and traditions.

- **Practice a Language** (3 steps): A partner who never gets tired. (card: *Practice Partner*)
- **Translate With Care** (3 steps): Useful, not perfect. (card: *Translate Care*)
- **Explore a Culture** (3 steps): Stories and traditions. (card: *Explore Culture*)
- **Phrases for the Trip** (4 steps): Say hello in any language. (card: *Phrase Sheet*; template: *Phrase Sheet Template*)
- **Mission: Trip Time** (5 steps): From idea to itinerary. (card: *Trip Time*)
- **BOSS: The Tongue-Tied Traveler** (6 steps): a mixed review of the whole tier.

### Sidetrack: School & Teaching
*Students, parents, teachers, tutors*  
Study smarter, explain hard topics, make quizzes, and plan lessons.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 63: Study Smarter
*Remember more in less time*. Summaries, flashcards, quizzes, study plans and explanations that fit how you learn. Use AI to learn, not to skip learning.

- **Understand It First** (3 steps): Get the big picture. (card: *Explain + Check*)
- **Flashcards and Quizzes** (3 steps): Test yourself. (card: *Cards + Quiz*)
- **A Study Plan** (3 steps): A little each day. (card: *Study Plan*)
- **Explain It Back** (4 steps): Prove you understand. (card: *Teach It Back*; template: *Teach-Back Template*)
- **BOSS: The Cram Monster** (6 steps): a mixed review of the whole tier.

#### Tier 64: Teach Others
*Lessons, quizzes and clear explanations*. For tutors, teachers and anyone who explains things. Plan lessons, make activities, and explain at different levels.

- **Plan a Lesson** (3 steps): Goal first. (card: *Lesson Plan*)
- **Explain at Any Level** (3 steps): One idea, three ways. (card: *Three Levels*)
- **Activities and Quizzes** (3 steps): Keep it active. (card: *Activities + Quiz*)
- **Exit Tickets** (4 steps): End class with a check. (card: *Exit Ticket*; template: *Exit Ticket Template*)
- **BOSS: The Blank Lesson Plan** (6 steps): a mixed review of the whole tier.

#### Tier 65: Parents & Homework
*Help without doing it for them*. Understand new school methods, help kids learn rather than just finish, and keep a good partnership with teachers.

- **Understand the Homework** (3 steps): Decode the new methods. (card: *Decode Homework*)
- **Guide, Do Not Do** (3 steps): Questions that teach. (card: *Guide*)
- **Work With the Teacher** (3 steps): Clear, kind messages. (card: *Teacher Team*)
- **Reading Together** (4 steps): Help your child read. (card: *Reading Chat*; template: *Reading Chat Template*)
- **Mission: Homework Night** (5 steps): Help without doing it for them. (card: *Homework Night*)
- **BOSS: The Homework Hydra** (6 steps): a mixed review of the whole tier.

### Sidetrack: Home Projects & Garden
*Fix-it, DIY, yard, decorating*  
Plan projects, fix small things, grow a garden, and decorate on a budget.  
**3 tiers, 13 lessons, 3 boss fights.**


#### Tier 66: Projects & Repairs
*Plan it, do it safely*. Plan home projects, get step-by-step help for small repairs, and know when to call a professional.

- **Plan a Project** (3 steps): Materials, steps, time. (card: *Project Plan*)
- **Fix Small Things** (3 steps): Troubleshoot first. (card: *Troubleshoot*)
- **When to Call a Pro** (3 steps): Know the line. (card: *Call a Pro*)
- **Material List** (4 steps): Do not forget a thing. (card: *Material List*; template: *Material List Template*)
- **BOSS: The Leaky Faucet** (6 steps): a mixed review of the whole tier.

#### Tier 67: Garden & Yard
*Grow, fix and enjoy*. Choose plants for where you live, plan a season, solve plant problems, and keep it manageable.

- **Pick the Right Plants** (3 steps): Where you live matters. (card: *Right Plants*)
- **Plan the Season** (3 steps): Little and often. (card: *Season Plan*)
- **Plant Problems** (3 steps): Yellow leaves, bugs and more. (card: *Plant Problems*)
- **Garden Calendar** (4 steps): Plant at the right time. (card: *Garden Calendar*; template: *Garden Calendar Template*)
- **BOSS: The Wilted Garden** (6 steps): a mixed review of the whole tier.

#### Tier 68: Decorate & Organize
*Make it yours on a budget*. Room makeovers, arranging furniture, seasonal decorating, and organizing every corner without overspending.

- **A Room Makeover** (3 steps): Style on a budget. (card: *Makeover*)
- **Seasonal Decorating** (3 steps): Trees, tables and porches. (card: *Seasonal Plan*)
- **Organize Every Corner** (3 steps): Closets, garage, kitchen. (card: *Organize*)
- **Budget Makeover** (4 steps): Style on a small budget. (card: *Budget Makeover*; template: *Budget Makeover Template*)
- **Mission: The Weekend Project** (5 steps): Plan it, buy it, do it safely. (card: *Weekend Project*)
- **BOSS: The Cluttered Corner** (6 steps): a mixed review of the whole tier.

---

## 10. The Codex

Everything the learner earns is kept in the **Codex**, a personal reference library they can use for the rest of their life. It has four tabs.

### Ideas: the Idea Vault (335 prompts)
Ready-to-copy prompts for real life, searchable and grouped into 15 categories. Each has a title and a full prompt the learner can paste into any AI app and customize. The Vault is open from the start, even before lessons, so a curious newcomer can try something right away.

| Category | Prompts |
|---|---|
| Kitchen | 25 |
| Home & Holidays | 25 |
| Family & Pets | 25 |
| Health & Wellbeing | 25 |
| Money & Shopping | 25 |
| Travel & Fun | 25 |
| Learning | 25 |
| Writing | 25 |
| Work & Career | 25 |
| Planning & Ideas | 25 |
| Automate & Agents | 25 |
| Small Business | 15 |
| Seniors & Tech Help | 15 |
| Caring for a Loved One | 15 |
| Creative | 15 |

### Cards (315)
Each lesson hands out a **card**: a named rule with a one-sentence explanation and an example prompt (for instance "The Starter Recipe": task, context, format). Cards show locked until the lesson is done, so the collection doubles as a progress tracker.

### Templates (66)
Fill-in-the-blank prompt skeletons with `[brackets]` to replace. Templates unlock with certain lessons. The full list:

- Tier 2: Starter Recipe Template
- Tier 3: Message Writer
- Tier 3: Plain-English Summarizer
- Tier 3: Plan Builder
- Tier 3: Decision Helper
- Tier 3: Personal Tutor
- Tier 3: Strengths Interview
- Tier 4: Interview-Me Starter
- Tier 4: Options Generator
- Tier 5: Role Starter
- Tier 5: Voice Matcher
- Tier 6: Few-Shot Template
- Tier 6: Structured Answer
- Tier 6: Layered Prompt
- Tier 7: Project Chain Starter
- Tier 7: Success Checklist
- Tier 7: Critique & Fix
- Tier 8: Grounded Answer
- Tier 9: The Blueprint
- Tier 9: Universal Message Template
- Tier 9: Standing Instructions Starter
- Tier 10: Prompt Improver
- Tier 10: Premortem
- Tier 10: Extractor
- Tier 11: Assistant Instructions
- Tier 11: Prompt Debugger
- Tier 11: Rubric Scorer
- Tier 12: Weekly Customer Email
- Tier 31: Tone Makeover Template
- Tier 32: Meeting Follow-Up Template
- Tier 33: Checklist Template
- Tier 34: Strengths Template
- Tier 35: About Me Template
- Tier 36: Thank-You Template
- Tier 37: Compare Paths Template
- Tier 38: Debrief Template
- Tier 39: Facts Card Template
- Tier 40: Training Guide Template
- Tier 41: First Customers Template
- Tier 42: Welcome Template
- Tier 43: Review Reply Template
- Tier 44: Weekly Check-In Template
- Tier 45: Voice Template
- Tier 46: Scene Doctor Template
- Tier 47: Bio Template
- Tier 48: Bedtime Template
- Tier 49: Group Message Template
- Tier 50: Pet Schedule Template
- Tier 51: Daily Rhythm Template
- Tier 52: Call Prep Template
- Tier 53: Ask for Help Template
- Tier 54: Symptom Log Template
- Tier 55: Walking Plan Template
- Tier 56: Evening Reset Template
- Tier 57: Trim Template
- Tier 58: Review Reader Template
- Tier 59: Scam Drill Template
- Tier 60: Day Trip Template
- Tier 61: Weekend Ideas Template
- Tier 62: Phrase Sheet Template
- Tier 63: Teach-Back Template
- Tier 64: Exit Ticket Template
- Tier 65: Reading Chat Template
- Tier 66: Material List Template
- Tier 67: Garden Calendar Template
- Tier 68: Budget Makeover Template

### Terms: glossary (176)
A searchable A-to-Z list of every term the course introduces, in plain words. Terms: A/B test, AI agent, AI chatbot, Account, Action, Action item, Active recall, Age-appropriate, Agenda, Agent, App, Approval step, Audience, Audit, Automation, Beta reader, Bias, Bias, Blueprint, Blurb, Brainstorm, Brainstorm, Brainstorm partner, Brand, Budget, Bullet point, Burnout, Call to action, Care plan, Career change, Caregiver, Chain, Chain of thought, Chat / conversation, Cheat sheet, Checklist, Checklist, Clarifying question, Classification, Constraint, Context, Context window, Cover letter, Curriculum, Custom instructions, Custom instructions, Customer, De-escalate, Decomposition, Deep research mode, Deepfake, Delimiter, Devil's advocate, Devil's advocate, Dictation, Draft, Draft, Edge case, Example (few-shot), Extraction, Fixed cost, Follow-up, Follow-up, Format, Framework, Free plan, Goal, Grounding, Guardrail, Hallucination, Handoff, Handoff note, Human in the loop, Human in the loop, Iteration, Iteration loop, Itinerary, Jargon, Kill switch, Knowledge cutoff, Learning goal, Least access, Lesson plan, Lesson plan, Marketing, Meal plan, Mental model, Meta-prompting, Milestone, Mock interview, Model, Morning brief, Multimodal, New chat, Next action, No-code tool, Notice, Offer, Outline, Pathway, Permission, Persona, Phishing, Pilot, Pitch, Plain words, Policy, Premise, Privacy, Procedure, Process, Project, Project / workspace, Prompt, Prompt chaining, Prompt engineering, Prompt injection, Prompt library, Prompt library, Quiz, Reading level, Reasoning model, Record keeping, Respite, Response, Reusable prompt, Revision, Rewrite, Rewrite, Role, Role prompt, Routine, Rubric, Résumé, STAR story, Scale a recipe, Script, Second opinion, Self-critique, Side hustle, Spaced practice, Starter Recipe, Strengths, Structured output, Subject line, Substitution, Success criteria, Summarize, Summarize, Sycophancy, Symptom, System prompt, Task, Template, Template, Test case, Theme, Tone, Tone, Tool, Trade-off, Training, Transferable skills, Triage, Trigger, Tutor, Tutor mode, Two-step sign-in, Vague prompt, Variable, Variable cost, Voice, Voice, Voice mode, Web search (in AI apps), Zero-shot.

---

## 11. Final exam and certificate

When the learner finishes the whole main journey, the **Final Exam** unlocks.

- **30 questions** drawn from across the main path (sidetracks are not tested).
- **80% to pass.** Questions come from every stage so it tests the whole skill set, not just the last tier.
- Passing awards the **Master of Prompt Craft** badge.
- A **certificate** is drawn on screen with the learner's name, their exam score and the date, and can be saved or screenshotted to share. It states plainly that it is a game certificate for fun and bragging rights, not an accredited academic degree.
- If they do not pass, they can review and retry. Nothing is locked forever.

---

## 12. Teaching approach and content rules

### Principles
- **One big idea per lesson,** explained simply, then practiced immediately.
- **Show, do not just tell.** Weak versus strong prompts side by side.
- **Real life first.** Examples are everyday: dinner, a letter from the bank, a toast, a birthday party, a tree, a leaky faucet.
- **Spaced repetition.** Missed items return in the same lesson, the Review Arena and the final exam.
- **Safe by default.** Learners are taught not to share passwords, account numbers or private details with AI.
- **Honest about AI.** The course repeatedly teaches that AI can be wrong, to flag uncertainty, to check facts and to use a real professional for medical, legal, financial and safety matters.

### Safety rules built into the content
- No medical diagnosis or dosing. Health lessons are about preparing for appointments and understanding words, always with a doctor and never instead of one.
- Legal, tax, license, pricing and product details are kept general, with "confirm with a professional or the official source" notes.
- Scam lessons use pretend scenarios and tell learners never to share real codes or numbers.
- Mental-wellbeing lessons keep to calm, basic coping and point to real people when someone feels unwell or unsafe.
- Caregiver lessons leave medicines blank on handoff sheets so a person fills them in.

### Model answers
Write challenges include sample answers at weak, okay and strong levels, so learners see how an answer improves.

---

## 13. Technical reference

- **Stack:** plain HTML, CSS and JavaScript. No frameworks, no libraries. Python 3 is only used to join the source files.
- **Size:** about 700 KB, one file.
- **Storage:** `localStorage` key `promptcraft_v1`. Fields include name, XP, streak, best streak, completed lessons, collected cards and templates, badges, missed questions, exam result and settings. Older saves keep working when new content is added, because lesson and boss ids are stable (`t{n}l{i}` and `t{n}b`).
- **Courses:** defined in `src/content/zz_courses.js`. Each tier has a `course` and an order `o`. Tiers flagged `core` drive ranks, XP thresholds and the exam pool. Sidetrack tiers do not.
- **Unlocking:** `courseUnlocked`, `courseDone` and `tierUnlocked` in `src/screens.js`. A stage needs the previous stage's bosses beaten. Sidetracks need Stage 2 done. Explorer mode bypasses all of it.
- **Authoring helpers (`src/core.js`, `src/content/_lib.js`):** `T()` a tier, `L()` / `LS()` a lesson (LS adds a card), `B()` a boss; step builders `teach`, `cmp`, `q` / `Q`, `mq` / `MQ`, `bld`, `srt`, `spt`, `mat`, `wr` / `W`; `C()` callout, `X()` copyable prompt box, `G()` / `GD()` glossary, `ID()` idea vault, `CRSDEF` / `SIDEDEF` courses.
- **Adding content:** add a `src/content/tNN.js` file, register a tier with `T({...})`, assign it a course and order in `zz_courses.js`, run `python3 build.py`, then run the robot test on the new tier number.
- **Speech:** the browser's `speechSynthesis`.
- **Certificate:** drawn on a `<canvas>` so no image files are needed.
- **Browsers:** current Safari, Chrome, Edge and Firefox. Tested in Chrome only (section 15).

---

## 14. Testing and quality

The `tests/` folder contains the tools used to verify every build. They use Node with `puppeteer-core` and a headless Chrome. Run `npm install` inside `tests/` once, and edit the Chrome path and the `index.html` path at the top of each script if they differ on your machine.

| Script | What it checks |
|---|---|
| `autoplay.js <path> <tier numbers>` | A "robot" plays whole tiers: answers every question, writes prompts, defeats bosses, and reports errors. It also flags any Write challenge whose own model answer would fail its own checklist. |
| `e2e.js` | Plays the entire course, passes the final exam, checks the certificate, the review arena, badge counts and rank at full XP. |
| `unlock.js` | Starts fresh and checks the unlock order: Stage 1 only, then Stage 2, then Stage 3 plus sidetracks, then the final exam. |
| `nav.js`, `nav2.js` | Navigation and screen-routing checks. |
| `vis.js`, `shots.js` | Take phone-size screenshots for visual review. |

### Results for this release
- Every one of the 69 tiers passes the robot play-through with **no console errors**.
- The end-to-end run passes the final exam at 100%, produces the certificate, completes the review and reaches rank **Prompt Master** (the test plays the main path, so it earns 93 of the 99 badges; the other 6 are for finishing sidetracks).
- The unlock order was verified from a fresh start.
- Layout was checked at phone size (390 x 844) in headless Chrome for the home, course, Codex, lesson and big-text screens.

---

## 15. Known limits and honest gaps

1. **Not tested on a real phone.** All testing was in headless Chrome at phone size. Please open it on an iPhone and an Android phone and note anything off, especially read aloud and big-text mode.
2. **Read aloud depends on the device's voice.** Quality and available voices vary.
3. **Content was written by AI and not independently fact-checked.** It deliberately stays general on products, prices, laws, taxes and medicine, and sends learners to confirm locally or with a professional. A human expert should review the Health, Money, Caregiving, Business and legal-adjacent sidetracks before wide public release.
4. **The Write checker is a heuristic.** It looks for signs of a good prompt (words and numbers), so an unusual but good prompt can be marked down and a keyword-stuffed one can pass. It is a coach, not a grader of meaning.
5. **Learners practice by typing, not by talking to a live AI.** The app gives copy buttons to try prompts in the learner's own AI app. It does not include a built-in chatbot.
6. **Sidetracks are a little lighter than the main path.** Each tier has 4 or 5 lessons plus a boss, while the main path's core tiers run 5 or 6.
7. **English only.**
8. **Progress lives on one device.** There is no cloud sync. Clearing browser data erases it.
9. **No analytics.** By design, so there is no way to see how many people use it or where they get stuck.

---

## 16. Ideas for what comes next

- Real-phone testing and fixes from what that finds.
- A human fact-check pass on the sensitive sidetracks.
- Deeper sidetrack boss fights and more templates.
- Printable one-page cheat sheets of the cards and templates.
- A "share my certificate" image export.
- Optional Spanish translation.
- Progress export and import so a learner can move to a new phone.
- A short onboarding quiz that recommends which sidetracks to take.

---

*Promptcraft. A single-file mobile web app. Everything in this package is yours to host, edit and rebuild.*
