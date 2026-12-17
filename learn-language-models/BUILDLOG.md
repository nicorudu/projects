# Build log: Learn Language Models

Newest first, one entry per build step. The project's history was folded into a few checkpoint commits, so the steps below follow the layers the repository describes. Only the last one carries a date.

## Step 7 · The checks

Verified on 2026-12-17, in a scratch copy of the private repository rebuilt with the sample hosting file. 128 automated tests passed: 17 for the Worker and hosted pages, 13 for the model engine and curriculum, and 98 for the game. A full-game check played each course from the first lesson to a passed final and a certificate link, including a real 240-step training run for the campaign, and reloaded to confirm the saves. A second check compared the Python and JavaScript models on 25 routes at 4 checkpoints, with a largest difference of 6.7e-16.

Not checked: email sign-in and certificate claiming on the live site. The repository says those need a live test with Clerk.

## Step 6 · The public site

The site opens at learn.nicorueda.com. A learner can play as a guest or sign in with a one-time code sent by email through Clerk, with passwords and social sign-in turned off. A small Worker checks the short-lived session signature, allows only the exact site address and serves the pages. The app does not store the email address. Progress and model weights are kept per account in the browser, and a certificate is claimed on the same browser. The certificate is unofficial.

![The sign-in screen, "Ready for the lab?", with Sign in with email, Play as guest and Create an account, beside a drawing of Pip](media/web/signin.webp)

![The home page at phone width, with the Start learning button and Pip](media/web/home-mobile.webp)

![The Build an LLM course page at phone width, with the course tabs, the guest preview note and the first chapter](media/web/course-mobile.webp)

## Step 5 · 124 lesson sections

Each chapter grows into short sections that teach one skill, work an example and give feedback on every choice: 44 sections on foundations, 40 on model mechanics and 40 on model training. A guest can open two per topic. Earlier saves stay, and old passes do not mark the new sections complete.

![Chapter 1 of Build an LLM on the circuit map: two open lesson sections and three that need sign-in, a lesson and guided practice ready, two locked labs and the chapter checkpoint](media/web/course-map-locks.webp)

![The lesson "How does a model guess what comes next?" with a worked example that counts endings after "please turn"](media/web/lesson.webp)

![Guided practice, question 1 of 2: after "pack a", what fraction of matching lines end in "map"? Three answers and a Check answer button](media/web/practice.webp)

## Step 4 · Three courses, 17 chapters

The three games become three courses with ordered chapters: 9 for Build an LLM, 4 for Tokenizer Lab and 4 for Training Arena. A chapter runs from an overview to lessons, guided practice, labs and a checkpoint, and passing the checkpoint opens the next chapter. Each course ends with a final of 8 questions, and 6 correct earns an unofficial certificate.

![The Build an LLM course page with its syllabus and the circuit map, "Pip's signal path"](media/web/course-map.webp)

![The Tokenizer Lab course page: 40 lesson sections in 4 chapters, a syllabus and the merge circuit](media/web/tokenizer-lab.webp)

![The Training Arena course page: 40 lesson sections in 4 chapters, a syllabus and the experiment grid](media/web/training-arena.webp)

## Step 3 · Build it again in Python

One Python file with no packages trains a separate small model that sends a ship to a destination. It learns from 20 routes and is checked on 5 combinations it never saw. A quickstart gives three one-line changes to try, such as adding a new ship, and a terminal player asks a downloaded browser model questions.

## Step 2 · A real model in the browser

Pip is a one-block transformer with a single attention head, written in JavaScript. The standard recipe learns 2,805 numbers. On the tested run the held-out loss fell from about 4.18 to 0.013 after 240 updates. You can chat with it, change the temperature, and select a word in a reply to see the odds and attention at that step. A trained model downloads as a JSON checkpoint that keeps the weights and the optimizer state, so training can resume.

The course says plainly what this proves. A low loss on the held-out prompts shows a narrow pattern was learned. It is not general knowledge.

## Step 1 · Seven parts and Pip

The first game is a campaign of seven stations: a predictor, a dataset, a tokenizer, embeddings, attention, a sampler and an optimizer. Each station starts with a small action, and a lesson comes before every activity. Replaying a station can only raise its star score. The seven parts come together as Pip, the model you train.

![The Learn Language Models home page: "Build your first LLM", a Start learning button, and the mascot Pip waving from a small machine](media/web/home.webp)
