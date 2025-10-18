# Design Process Overview

This page documents our design process for the HighFive social cooking coordination platform, from initial research through to prototype development.

---

## Project Summary
Students in shared accommodations often find it difficult to maintain healthy eating habits because of time constraints, budget limitations, and the challenges of coordinating with housemates. HighFive is designed as a social cooking platform that helps students plan, prepare, and share meals together. By reducing decision choices and encouraging collaboration, the platform aims to make healthy eating easier. Our main audience is adults aged 18–25, particularly university students living with housemates.

---

## Research Methodology
To understand our users and the problem space, we used a mix of research methods.

### Literature Review (Weeks 1–2)
We reviewed academic studies about eating behaviours in young adults, social computing in health, and mobile technologies for behaviour change. This gave us background knowledge on loneliness, disordered eating, and technology’s role in health. The review also highlighted gaps that our project could address.

### Primary User Research (Weeks 3–4)
We interviewed and surveyed students to learn about their cooking habits and challenges. Most said they cooked only a few times a week and preferred quick meals. Budget and health were major priorities, but many struggled to balance both. Shared cooking with friends was seen as enjoyable, yet difficult to coordinate. Many wanted tech support for recipes, nutrition, and collaboration.

We also observed kitchens in shared living spaces. We saw that peak cooking times created conflicts, ingredient sharing was often informal, and cleanup was a frequent source of friction. These insights helped us understand the context in which HighFive would be used.

---

## Requirements Analysis
From this research, we identified key requirements. The platform needs to save time, support budgeting, and make collaboration easy without adding extra stress. It should also provide simple nutrition support and adapt to users’ current situations. Important features include a shared meal calendar, recipe discovery with filters, cost-splitting, and group decision tools.

---

## Design Evolution
Our first concepts explored four areas: social meal coordination, quick recipe discovery, community recipe sharing, and smart kitchen management. Early sketches focused on calendars, group voting, duty distribution, recipe filters, and ingredient tracking.

We then created low-fidelity prototypes, including paper sketches and wireframes, to test these ideas. We experimented with group decision-making tools, recipe filtering, and communication methods. Testing helped us see what worked well and what confused users.

"ATTACH THE IMAGES"

---

## Current Prototype (Week 9)
We are now building an interactive prototype that brings these ideas together. So far, it includes a shared meal calendar, recipe discovery with filters, a group voting feature, and basic ingredient tracking. We are working on grocery store integration, real-time kitchen availability, and improved recipe sharing.

"ATTACH THE IMAGES"

---

## User Testing Insights (Weeks 8–9)
Initial testing showed that users liked the collaborative approach and found the group voting feature especially helpful. They said the interface felt intuitive but asked for more dietary options, better grocery integration, and clearer recipe displays. Based on this, we improved dietary filters, simplified group creation, and redesigned recipe layouts.

"ATTACH THE IMAGES"

---

## Evaluation Methods
We are testing usability by measuring task completion and timing, while also gathering user feedback on satisfaction. We are also comparing different designs, such as voting versus preference matching, and testing how recipe recommendations are made.

---

## Theoretical Foundations
Our design is informed by theories from social and mobile computing. We draw on awareness theory to support gentle awareness of housemates’ cooking plans, coordination theory to manage shared tasks, and activity theory to view cooking as a social system. We also consider the difference between place and space, recognising both the physical kitchen and the social relationships that surround it.

---

## KitchenKat UI Analysis: Theory-to-Practice Mapping

### Screen 1: Kitchen Overview Dashboard

#### "Keep your kitchen in the flow" Header
This tagline sets the tone for what KitchenKat aims to do — keep things running smoothly without making the tech the focus. That’s straight from **Weiser’s idea of ubiquitous computing**: tech should fade into the background and help coordination happen naturally. We also wanted to keep what’s good about in-person communication, like chatting while cooking or leaving fridge notes, which links to **Hollan and Stornetta’s** point about going “beyond being there” without losing the value of real-world moments.

#### Kitchen Currently Active? Status + “Join Queue” / “Get Notified” buttons
This came from **Schmidt’s ideas about awareness**. People need to know when the kitchen’s free, but not through constant tracking or awkward conversations. The “Join Queue” option makes coordination explicit, so no one’s guessing whose turn it is. It also touches on **Grudin’s fairness issue** — some people do the work of waiting, while others just benefit. Adding both buttons helps balance that out. **Kraal’s “articulation work”** fits perfectly here too, because we’re making that invisible coordinating effort visible.

#### "Bin is full — needs taking out — Kiran" Alert
This feature shines a light on invisible household labour. Naming Kiran directly builds in accountability — what **Winner** would call the politics of artifacts. The design itself sets up social responsibility. It also fits with **Grudin’s idea of making work visible** so it’s shared fairly, and **Kraal’s articulation work** because it turns quiet, behind-the-scenes coordination into something clear and trackable.

#### Avatars with Household Member Indicators (Y, P, K, S, +1)
We wanted people to know who’s around without it feeling like surveillance. That’s straight from **Schmidt’s awareness theory**: share enough to coordinate, but not too much. The coloured initials add **social presence (Erickson)** and help build accountability in a light-touch way. It’s also a small nod to **Satyanarayanan’s context awareness** — the system adapts based on who’s home.

#### Task Manager Card (colour-coded status: KitchenKat, needs attention, in progress, available)
Colour-coding helps reduce the mental effort of keeping track. **Kraal’s articulation work** reminds us that people shouldn’t need to think hard just to stay organised. Different users need different levels of visibility, which connects to **Schmidt’s idea that awareness should be selective**. Ethically, following **Loke and Matthews**, the colours and wording make the system more accessible and easy to understand.

#### Supply Stock Card (Urgent needs, Running low, Well stocked)
This automates what people usually do mentally — remembering what’s running out. That’s **Weiser’s invisible computing** in practice. It also responds to **Grudin’s fairness idea**: if one person always tracks the groceries, the workload’s unfair. Shared visibility spreads that responsibility. But **Akrich** would remind us that the categories themselves assume certain things — like people having the means and time to restock — which reflect middle-class assumptions baked into the design.

#### Recent Activities Feed
People don’t need live chats to stay in sync. **Hollan and Stornetta’s “beyond being there”** captures this idea of asynchronous awareness — seeing updates without needing meetings. The timestamps help provide context, as **Schmidt** highlights, and the activity stream builds gentle accountability (**Erickson**) since everyone’s contributions are visible.

#### House Notes
This is basically the digital version of sticky notes on the fridge. It lets people leave quick updates without interrupting anyone. **Hollan and Stornetta** would call it complementary to face-to-face talk. **Aoki’s sotto voce** idea also fits — quiet coordination that doesn’t demand attention. And from **Grudin’s view**, the low-effort note-leaving balances contribution and benefit, keeping participation simple.

---

### Screen 2: Task Manager Detail View

#### KitchenKat Avatar + “I shall keep an eye on you” tagline
We made KitchenKat playful to keep it friendly, not bossy. That links back to **Weiser’s notion of calm tech** that feels natural, not intrusive. **Erickson’s work on motivation in social systems** also guided us — people respond better to design with personality. The line could sound creepy, but the tone turns it into something supportive, echoing **Loke and Matthews’ ethical design ideas**.

#### Priority-based Task Lists (Immediate / This Week / Monthly)
This layout came from **Kraal’s articulation work**. People naturally plan around time, so we structured the list that way to reduce confusion. **Schmidt’s ideas on awareness** shaped how we highlighted urgent items first. And after reading **Bernstein’s critique of overwhelming systems**, we avoided dumping every task on one page.

#### Task Creation Form (Description, Category, Priority)
Our task categories — Cleaning, Supplies, Cooking, Maintenance, Organisation — reflect assumptions about what happens in a household. **Akrich’s “de-scription”** reminds us those choices embed bias. **Winner’s politics of artifacts** says the same: defining categories shapes what counts as real work. At the same time, **Grudin’s fairness perspective** shows that making categories explicit helps share work evenly. **Loke and Matthews’ ethics** angle supports clarity as a way to reduce conflict.

#### User Initial Badges (e.g., “C” on “Clean the front cabinet”)
Attribution was essential. Without credit, people lose motivation. The initials make responsibility clear, supporting **Grudin’s fairness principle** and **Erickson’s social presence** ideas. **Schmidt’s awareness** again — everyone can see who’s doing what without endless check-ins.

#### Drag / Drop Task Completion
We wanted finishing a task to feel satisfying and easy. The drag-and-drop action draws from **Weiser’s idea of natural interaction** and our discussions about tangible design. **Loke and Matthews’ ethics** again show up here — the easier it is to mark something done, the more likely people will keep using the system.

---

### Screen 3: Supply Management (SupplyWorm)

#### "SupplyWorm will manage your logistics!" Intro
We used a character again to make a dull task more fun. **Erickson’s social computing** work shows that playful design boosts engagement. **Weiser’s calm tech** idea comes through here too — the friendly worm softens the tech’s presence. It also came from our speculative design reflections: imagining a future where domestic automation feels warm and human, not robotic.

#### Supply Status Categorisation (Urgent / Running low / Well stocked)
This three-level system keeps information simple. **Schmidt’s awareness work** is all about giving just enough detail for action. You don’t need numbers — just whether something’s running out. **Satyanarayanan’s context awareness** comes in here too — this could link to reminders when you’re near a shop. And for **Grudin**, shared visibility means the mental load doesn’t fall on one person.

#### Urgent Items with User Attribution (e.g., “reported by Emma”)
This makes the invisible work of noticing visible. **Kraal’s articulation work** shows how coordination depends on this kind of invisible checking. **Grudin’s fairness principle** ensures the person who spots the issue gets credit. And **Erickson** would note that visible attribution adds a bit of social pressure for others to contribute too.

#### Report Supply Issue Form
We added an optional note field because sometimes “running low” needs context. That idea came from **Clark and Brennan’s grounding theory** — communication should allow clarification. **Aoki’s sotto voce** fits too — it’s a discreet way to report issues without disrupting others. **Hollan and Stornetta’s asynchronous communication** also influenced this — people can respond when it suits them.

#### Status Options (Running low / Empty / Expired)
These statuses give the right level of detail (**Schmidt’s awareness** again) but they also show assumptions. **Akrich’s lens** reminds us that not everyone tracks expiry dates, and that reflects a certain kind of household. **Loke and Matthews’ ethical design principles** helped us use clear, simple language to avoid confusion.

#### Item-specific Notes from Community
This part shows **Bernstein’s point about unpredictability in social systems**. People express urgency, emotions, or frustration in ways we can’t control. **Grudin’s fairness lens** says that visibility helps coordination, but it can also create pressure or guilt. **Winner** would argue that our design lets some voices get amplified, which shows how even small design choices carry power dynamics.

---

### Theoretical Synthesis: From Readings to Interface

Across the whole prototype, you can see how theory shaped our design. **Kraal’s articulation work** is everywhere — tasks, alerts, and updates make invisible coordination visible. That connects directly to **Grudin’s disparity problem**: if people put in effort but aren’t recognised, the system fails. So we made sure contributions are easy to track through initials, timestamps, and “reported by” labels.

We also aimed to balance effort and reward. Quick actions like drag-to-complete and one-tap notes lower the cost of participation, while public activity logs make contributions visible. It’s about making it easy to help out and easy to see who’s helping.

**Schmidt’s awareness ideas** shaped the layout. Not everyone needs to see everything. The colour-coded systems create layered awareness: quick scanning for everyday use, deeper info when needed. We tried to avoid the “everyone sees everything” trap by designing shared but selective spaces like Recent Activities and House Notes.

Ethics guided everything too. **Loke and Matthews’ ideas** shaped how KitchenKat and SupplyWorm act as friendly helpers rather than surveillance tools. We stayed away from competitive features like leaderboards to avoid toxic dynamics, which reflects **Winner’s warning** that every design choice embeds values.

**Akrich’s description** helped us see our own blind spots — like assuming all users have smartphones, data, or time for meal planning. That’s not true for everyone. We can’t fix all those limitations as students, but being aware of them keeps our design grounded and responsible. That awareness itself is probably one of the biggest things we learned through this whole process.

---

## Next Steps (Weeks 10–13)
In the coming weeks, we plan to complete a high-fidelity prototype with full multi-user features and location-based recommendations. We will refine it based on further testing, prepare a poster and demo materials, and finalise documentation. The project will conclude with evaluation sessions and analysis of how well the platform supports collaboration.

"ATTACH THE IMAGES"

---

## Challenges and Limitations
We faced several challenges during development. These included technical limits when balancing feature scope with time, difficulty recruiting enough users from our target group, and the challenge of keeping the project focused. Measuring the long-term impact of coordination tools was also difficult within our timeline.

---

## References
[References from our presentation and academic sources will be added here]