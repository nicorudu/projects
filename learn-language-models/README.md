# Learn Language Models

A hands-on course site that teaches how a language model works. You build and train a tiny one in the browser, chat with it, watch how a tokenizer joins letters into pieces, and run controlled training experiments. It is live at **[learn.nicorueda.com](https://learn.nicorueda.com)**.

![The Learn Language Models home page: "Build your first LLM", a Start learning button, and the mascot Pip waving from a small machine. Three courses and 17 topics are listed below](media/web/home.webp)

## What it is

Three courses in one site, each split into topics. A topic starts with a lesson and a worked example, then guided practice and real labs, and ends with a short checkpoint.

1. **Build an LLM.** Start with next-word prediction and assemble seven parts. Train a tiny transformer called Pip, chat with it and inspect its reply one token at a time. It ends with an optional build in Python.
2. **Tokenizer Lab.** Count neighboring pieces, join the most frequent pair, and apply the learned rules to a word that was not in training. Compare token counts before and after.
3. **Training Arena.** Predict a result, run real training, change one variable and compare what was measured. The experiments never replace the campaign model.

Between them there are 17 chapters and 124 lesson sections: 44 on foundations, 40 on model mechanics and 40 on model training.

## Status

Building. The course site is up at learn.nicorueda.com. Anyone can open it and try the course as a guest. Signing in with email saves progress.

| Area | State |
|---|---|
| Courses | Three courses, 17 chapters, 124 lesson sections |
| Guest preview | The chapter overview, the first two sections and guided practice in every topic, with nothing saved |
| Sign in | Email with a one-time code, through Clerk. No password and no social sign-in. Progress saves in that browser, not across devices |
| Certificates | Finish a course and pass its final with at least 6 of 8 to claim an unofficial certificate. It is based on a browser-reported result and is not independently verified |
| Tests | 128 automated tests pass, plus a full-game check that plays all three courses to a certificate |
| Not yet checked | Email sign-in and certificate claiming on the live site. The code says these need a live test with Clerk |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and pictures of the real site.

## About the pictures

The pictures are screenshots of the live site in guest mode, taken on 2026-12-17. No account was used and nothing is saved.

## What it looks like

**Pick how to start.** A learner signs in with an email code, or plays as a guest.

![The sign-in screen, "Ready for the lab?", with Sign in with email, Play as guest and Create an account, beside a drawing of Pip](media/web/signin.webp)

**See the whole course.** The circuit map shows every chapter in order. A guest can open two sections per topic. The rest, the live labs and the checkpoint show as locked until sign-in.

![Chapter 1 of Build an LLM on the circuit map: two open lesson sections and three that need sign-in, a lesson and guided practice ready, two locked labs and the chapter checkpoint](media/web/course-map-locks.webp)

**Learn one skill at a time.** Each lesson works a small example before it asks for anything.

![The lesson "How does a model guess what comes next?" with a worked example that counts endings after "please turn"](media/web/lesson.webp)

**Practice with feedback.** The guided practice asks two short questions and explains each answer.

![Guided practice, question 1 of 2: after "pack a", what fraction of matching lines end in "map"? Three answers and a Check answer button](media/web/practice.webp)

**Three different courses.** The tabs switch between them.

![The Tokenizer Lab course page: 40 lesson sections in 4 chapters, a syllabus and the merge circuit](media/web/tokenizer-lab.webp)

![The Training Arena course page: 40 lesson sections in 4 chapters, a syllabus and the experiment grid](media/web/training-arena.webp)

**It works on a phone.** I checked the home page, the sign-in screen and all three course pages at 390 pixels wide, and none of them scrolls sideways.

![The home page at phone width, with the Start learning button and Pip](media/web/home-mobile.webp)

![The Build an LLM course page at phone width, with the course tabs, the guest preview note and the first chapter](media/web/course-mobile.webp)

## How it works

```mermaid
flowchart LR
    O["Chapter overview"] --> L["Lesson sections"] --> P["Guided practice"] --> B["Labs"] --> C["Checkpoint"]
    C -->|"pass"| N["Next chapter"]
    N -.-> F["Course final: 6 of 8"] -.-> S["Unofficial certificate"]
```

The model in the browser is small on purpose. It is a one-block transformer with one attention head, written in JavaScript, and it learns from small sets of original example questions. The standard recipe has 2,805 numbers to learn. A low loss on its held-out prompts shows it learned a narrow pattern. It does not show general knowledge, and the course says so.

The project is easiest to follow as seven layers.

### Step 1: the seven parts and Pip

The first game is a campaign. Seven stations each give one part of a language model: a predictor, a dataset, a tokenizer, embeddings, attention, a sampler and an optimizer. Each station starts with a small action, and a lesson comes before every activity.

### Step 2: a real model in the browser

Pip is a tiny causal transformer. It trains in the page, and you can chat with it, change the temperature, and click a word in a reply to see the odds and the attention behind that step. A trained model downloads as a JSON checkpoint with its weights and optimizer state, so training can continue later.

### Step 3: build it again in Python

One Python file with no packages trains a separate small model that routes ships to destinations. It learns from 20 routes and is checked on 5 combinations it never trained on. A quickstart gives three changes to try, and a terminal player lets you ask a downloaded model questions.

### Step 4: three courses, 17 chapters

The three games become three courses with ordered chapters. Each chapter has a lesson, guided practice, labs and a checkpoint, and passing it opens the next chapter. A course final and an unofficial certificate close each course.

### Step 5: 124 lesson sections

Every chapter grows into short sections that each teach one skill, work an example and give feedback on each choice. Saves from before the expansion stay, and old passes do not mark the new sections complete.

### Step 6: the public site

The site goes live at learn.nicorueda.com. A learner can play as a guest or sign in with an email code, and a small Worker checks the session and serves the pages. The app does not store the email address and has no account database. Progress and model weights are kept per account in the browser.

### Step 7: the checks

The project has its own tests and a full-game check that plays each course to a certificate. An older edition is kept on a separate branch in the private repository, so the public site's sign-in and progress rules do not mix with it.

## Tech

JavaScript for the courses, the model and the Worker, Python for the build step and the capstone, Node's test runner for the checks, and Clerk for email sign-in. The code is private. This folder is the public write-up.
