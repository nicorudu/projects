# AFib ECG Explorer

A neural network that looks at a 10-second heart recording (a 12-lead ECG) and scores how much it looks like atrial fibrillation, the most common heart rhythm disorder. I tested it as honestly as I could: against simple rules, at two hospitals it never saw, on deliberately damaged ECGs, and with a direct check of what it's looking at. It's a research demo built on public data, not a medical device.

![The app reading a test ECG labelled atrial fibrillation: the AFib score sits above both thresholds, blue shading on the 12-lead ECG shows which moments the score came from, and below it are the rhythm scores and the five diagnostic groups](media/web/app-afib-example.webp)

I took 277 normal ECGs that the network had correctly cleared and erased one small thing: the bump just before each heartbeat, the P wave. Its median AFib score jumped from 0.00003 to 0.285, and 112 of the 277 crossed its alarm line. Erasing an equally long piece of the bigger T wave barely moved it. The network had learned to lean, at least partly, on one of the two clues a cardiologist uses: in AFib, the P waves are gone. The test doesn't rule out the other clue, beats that come at irregular gaps.

![AFib score of the same 277 normal ECGs before and after erasing their P waves, and after erasing part of their T waves as a control: only erasing P waves sends many of them over the threshold](media/web/p-wave-erasure.webp)

**Try it:** The live demo is not deployed yet. The video shows the app running.

## Watch the walkthrough

[![I Built an AI That Scores ECGs for AFib. Then I Tried to Break It](https://i.ytimg.com/vi/XgS-LdiXdfQ/hqdefault.jpg)](https://www.youtube.com/watch?v=XgS-LdiXdfQ)

**[I Built an AI That Scores ECGs for AFib. Then I Tried to Break It](https://www.youtube.com/watch?v=XgS-LdiXdfQ)** (YouTube, 7 minutes). The app reading real ECGs, how it's built, how well it does, and what breaks it.

## Why I built this

AFib is common, often silent, and dangerous. It's the most common heart rhythm disorder, and it gets more common with age, from under 0.2% of adults younger than 55 to about 10% of people 85 or older. Depending on the group studied, 10% to 40% of people with it have no symptoms, and meta-analyses cited by the 2023 US guideline put the stroke risk with AFib at 2.4 times that without it. It also comes and goes, so an ECG can look normal between episodes.

So I wanted to know three things. How well can a small network, trained on two CPU cores with no GPU, spot AFib on a standard ECG, and does that hold up at other hospitals? Can the minutes before an episode give it away? And can a normal-looking ECG carry hints of AFib that shows up on another day?

It's also how I'm learning deep learning properly. Every file explains what it does and why, and a study guide maps each one to free course material.

## Status

Built and tested end to end on public data, with a walkthrough video; a hosted demo is next. The 12-lead model is trained, compared with simple methods, tested at two outside hospitals, explained, and stress-tested on damaged ECGs. The one-lead model has been to the outside hospitals too, the five-group model and the hidden-risk study are done, and the demo app is ready to deploy.

| Area | State |
|---|---|
| Data | PTB-XL: 21,799 public 12-lead ECGs from 18,869 people, split by person with the dataset's official folds |
| Baseline | Ten beat-timing numbers + gradient boosting: AUROC 0.979 on the test fold |
| Network | 1D ResNet on 12 leads: AFib AUROC 0.990 (95% CI 0.978–0.997) on 2,098 test ECGs it never saw |
| Other hospitals | The same model, unchanged: AUROC 0.990 in China and 0.936 in Georgia, USA; the one-lead model 0.981 and 0.927 |
| What it looks at | Saliency maps, plus a causal test: erasing P waves |
| The minutes before an episode | Right for 19 of 28 people on the 2001 challenge's test set: not significant |
| Hidden risk | Done, and weak: matched for age and sex, the AF detector's score alone reaches AUROC 0.609 on normal ECGs recorded before a first AFib ECG; unmatched, it adds little over age and sex, and per patient or 30+ days before AFib it is close to chance |
| Stress test | Done: the ranking survives moderate noise, baseline wander or flat leads, but a fixed threshold doesn't; fed lead I alone, the 12-lead model drops to AUROC 0.735 |
| One lead, five diagnostic groups | Trained: from lead I alone, AFib AUROC 0.989; five diagnostic groups from 12 leads, macro AUROC 0.930 |
| Video | [The walkthrough](https://www.youtube.com/watch?v=XgS-LdiXdfQ) on YouTube |
| Demo | A Gradio app with six example ECGs and uploads, ready for a free Hugging Face Space |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and real output.

## What it looks like

**Read an ECG.** Pick one of six test ECGs (normal, AFib, atrial flutter, a heart-attack pattern, one extra beat, a noisy recording) or upload your own. The app draws it on ECG paper, shades the moments the score came from, compares the score with two thresholds, and lists every rhythm score and five diagnostic groups. It never words a result as a diagnosis.

**See where it looks.** Six test ECGs chosen by a fixed rule, not by eye: three caught AFib, one missed AFib, one false alarm and one normal ECG. Orange pushes the score toward AFib, purple away from it.

![Six test ECGs, leads II and V1, with HiResCAM shading: orange on the stretches between beats in the AFib ECGs, mostly purple on the normal ECG](media/web/saliency-examples.webp)

**Spot the rhythm.** The classic sign of AFib is beats that come at irregular gaps. In this normal ECG the gaps between beats have a standard deviation of about 20 ms; in this AFib ECG, about 188 ms, at almost the same heart rate.

![Lead II of a normal and an AFib ECG with each gap between beats in milliseconds: even in the first, scattered in the second](media/web/sinus-vs-afib-rhythm-strip.webp)

## How it works

```mermaid
flowchart LR
    subgraph data["Public data, PhysioNet"]
        PTB["PTB-XL<br/>21,799 ECGs, 12 leads<br/>Germany, 1989-1996"]
        EXT["Challenge 2021<br/>Georgia, USA<br/>Chapman-Shaoxing, China"]
        AFP["2001 PAF challenge<br/>30-min Holter recordings"]
    end
    subgraph build["Train and test"]
        BASE["Baseline<br/>10 beat-timing numbers"]
        NET["1D ResNet<br/>12 leads, lead I,<br/>5 diagnostic groups"]
        EVAL["Evaluate once on the test fold<br/>thresholds fixed on validation"]
    end
    subgraph check["Check"]
        XVAL["Other hospitals<br/>model unchanged"]
        EXPL["Saliency maps<br/>P-wave erasure"]
        ROB["Stress test<br/>noise, wander, flat leads"]
    end
    subgraph questions["Harder questions"]
        HR["Hidden risk<br/>normal ECGs of people<br/>with AFib on another day"]
        PAF["Minutes ahead<br/>early beats before onset"]
    end
    APP["Gradio app<br/>Hugging Face Space"]
    PTB --> BASE --> EVAL
    PTB --> NET --> EVAL
    EVAL --> XVAL
    EXT --> XVAL
    EVAL --> EXPL
    EVAL --> ROB
    PTB --> HR
    AFP --> PAF
    NET --> APP
```

**The rule that shapes everything: choose on one set of patients, score on another, once.** PTB-XL's authors split its patients into ten folds. Everything learns on folds 1 to 8. Everything that has to be *chosen* (the best training epoch, both alarm thresholds, whether to recalibrate) is chosen on fold 9. Fold 10 is scored once, at the end. No person appears in two folds, because a network can learn to recognise a person instead of a rhythm. Confidence intervals redraw whole patients for the same reason.

### Step 1: look at the data first

About 7 in 100 ECGs show AFib. A "model" that always answers "no AFib" is 93.08% accurate and catches none of the 152 AFib ECGs in the test fold. That's why nothing here is judged by accuracy. Instead, mostly **AUROC**: pick one AFib and one non-AFib ECG at random, and it's how often the model gives the AFib one the higher score (0.5 is a coin flip, 1.0 is perfect).

### Step 2: a simple baseline to beat

Turn each ECG into ten numbers about how regular the heartbeat is, and let classic models learn from them. Gradient boosting reaches AUROC 0.979 (0.971–0.985) on the test fold; age and sex alone, with no ECG at all, reach 0.768. Any network has to beat both.

### Step 3: the network

A one-dimensional ResNet with about 2.7 million weights: residual blocks slide small filters along time, so the same detector ("is there a P wave here?") works at every moment. It learns from random 5-second crops of each 10-second ECG and scores a full ECG by averaging three windows. Training took about 38 minutes on 2 CPU cores.

### Step 4: is it better, and what does it look at?

On the same test ECGs it beats the baseline by a small but consistent margin in AUROC, and by a lot in false alarms: to catch the same 137 AFib ECGs it raises 12 false alarms where the baseline raises 75. Standard Grad-CAM heatmaps came out blank for 88 of 137 confidently flagged AFib ECGs, a known weak spot when a network takes the maximum over time; HiResCAM gives faithful maps, and the P-wave erasure above tests what they suggest.

### Step 5: two hospitals it never saw

I ran the model unchanged, with the thresholds fixed on PTB-XL, on 10,292 ECGs from Georgia, USA, and 10,247 from Chapman-Shaoxing, China. Each was converted from 500 to 100 samples per second with an anti-aliasing filter, put in the same units and lead order, and checked against the source files. Later the one-lead model went through the same test.

### Step 6: the minutes before an episode

The 2001 PhysioNet challenge has 30-minute recordings from people whose AFib comes and goes, some ending right before an episode. Using only beat timing, I froze my rules on the learning set before reading the published test answers, then scored the test set once.

### Step 7: hidden risk

Inside PTB-XL, normal-rhythm ECGs of 156 people who have AFib or atrial flutter on another visit, against normal-rhythm ECGs of 1,721 people with at least two ECGs and never any AFib. Every model has to beat age and sex alone, and the AF detectors are *cross-fitted*: five smaller networks, each trained without the patients it scores. Matched for age and sex, the detector's score alone separated the 89 normal ECGs recorded before a first AFib ECG from 778 matched control ECGs with AUROC 0.609 (95% CI 0.539–0.673), where age and sex alone scored 0.503. Unmatched, deep features added little over age and sex, and scored per patient the matched result was 0.559 (0.488–0.631), close to chance. Most of that came from ECGs recorded within 30 days of the first AFib ECG (0.638, 0.566–0.713, 55 ECGs); for the 34 recorded 30 or more days before, it was 0.560 (0.439–0.676), an interval that also includes chance. A weak signal on a small cohort, not an early warning.

![Flow chart of the hidden-risk cohort: from 21,799 PTB-XL ECGs to 238 normal-rhythm ECGs of 156 people with AFib on another visit, and 3,800 control ECGs of 1,721 people, with the age- and sex-matched subsets](media/web/hidden-risk-cohort.webp)

![AUROC with 95% intervals for five feature sets in seven hidden-risk analyses, and each one's gain over age and sex: small gains once groups are matched for age and sex, little or none without matching](media/web/hidden-risk-auroc.webp)

### Step 8: a stress test

Hospital ECGs are cleaner than what a patch or a watch records. So I damaged the test ECGs on purpose (white noise, a wandering baseline, leads set flat, only some leads, half or double the gain, only the first 5 seconds) and scored them again with the unchanged 12-lead model, to see what breaks first.

## How well it works

**Spotting AFib on the test fold** (2,098 ECGs from 1,823 people, 152 with AFib):

| Measure | 12-lead network |
|---|---|
| AUROC (95% CI) | 0.990 (0.978–0.997) |
| At the screening threshold: AFib caught | 142 of 152, sensitivity 93.4% (89.2–97.0%) |
| At the screening threshold: false alarms | 49 of 1,946, specificity 97.5% (96.7–98.2%) |
| At the balanced threshold: AFib caught | 137 of 152, sensitivity 90.1% (85.1–94.5%) |
| At the balanced threshold: false alarms | 14 of 1,946, specificity 99.3% (98.9–99.6%) |
| Same catch as the baseline, false alarms | 12 against 75 |
| All 12 rhythm types, average AUROC | 0.967 (0.951–0.981); the published benchmark's ResNet 0.946, its ensemble 0.965, with different settings |
| Lead I only ("smartwatch-style"), AUROC (95% CI) | 0.989 (0.982–0.995) |

Sensitivity is the share of AFib ECGs flagged; specificity the share of the others left alone. Both thresholds were set on validation data: the *screening* one to catch 95% of AFib there, the *balanced* one for the best of both.

**What that means for 1,000 people.** If 2% had AFib (an assumed screening group, not measured), the balanced threshold would catch about 18 and miss 2, with about 7 false alarms: a flag would be right about 72% of the time. In the hospital test fold, where AFib is more common, it's 91%. Same model; rarer AFib means a bigger share of flags are false.

![Four icon arrays of 1,000 people each, at the balanced and screening thresholds, with AFib in 7.2% of people (as in the test fold) or an assumed 2%: caught, missed, false alarms and correctly left alone](media/web/per-1000-people.webp)

**Two hospitals it never saw** (model and thresholds unchanged):

![ROC curves on the PTB-XL test fold, Georgia and Chapman-Shaoxing for the 12-lead model (left) and the one-lead model (right): China's curves lie close to PTB-XL's, Georgia's rise more slowly](media/web/other-hospitals-roc.webp)

| Site | ECGs (AFib) | 12-lead AUROC (95% CI) | AFib caught at the balanced threshold | Non-AFib left alone | One-lead AUROC (95% CI) |
|---|---|---|---|---|---|
| PTB-XL test, Germany | 2,098 (152) | 0.990 (0.978–0.997) | 90.1% | 99.3% | 0.989 (0.982–0.995) |
| Chapman-Shaoxing, China | 10,247 (1,780) | 0.990 (0.989–0.992) | 99.0% | 92.9% | 0.981 (0.979–0.984) |
| Georgia, USA | 10,292 (568) | 0.936 (0.921–0.949) | 79.8% | 96.4% | 0.927 (0.912–0.942) |

The China result held fully. Georgia dropped, and part of that is the labels: 40 of its 568 AFib ECGs also carry a label that can't be true on an AFib strip, such as "sinus bradycardia". Without them, AUROC is 0.949. In China most false alarms were other fast atrial rhythms such as atrial flutter, which the training data barely contains: 46% of its 602 false alarms carry a flutter label. And at both new sites the model's probabilities ran too high, so they'd need recalibrating before anyone read them as risks. The one-lead model, also unchanged, ranks AFib almost as well as twelve leads at both sites.

**Damaged ECGs** (the 12-lead model, unchanged, on the same 2,098 test ECGs):

![For each kind of damage: AFib AUROC with 95% CI on the left, mostly close to the clean value; sensitivity and specificity at the balanced threshold on the right, which move much more](media/web/stress-test.webp)

The ranking survives moderate damage: AUROC 0.987 or higher with noise up to 0.1 mV (a normal heartbeat spike is about 1 mV tall), 0.981 (0.965–0.992) with 0.5 mV of baseline wander, 0.984 (0.974–0.993) with 6 of the 12 leads flat. A fixed threshold doesn't: at 0.2 mV of noise, the balanced threshold catches only 50.0% of AFib ECGs instead of 90.1%. And fed lead I alone, the 12-lead model scores 0.735 (0.687–0.784), while the network trained on lead I scores 0.989 (0.982–0.995). A device with fewer or noisier leads needs its own model and its own threshold. The damage is synthetic, so real motion and electrode problems may behave differently.

**The minutes before an episode** (2001 challenge, official test set):

![Mean early beats per 5 minutes: in recordings that end at AFib onset they climb toward the onset; far from an episode they stay flat](media/web/early-beats-before-afib.webp)

| Task | My result | Best published in 2001 |
|---|---|---|
| Which of two recordings comes right before AFib? | 19 of 28 (68%, 95% CI 48–84%; p = 0.087) | 22 of 28 (unofficial), 20 of 28 (official winner) |
| Who has AFib that comes and goes? | 32 of 50 (calling everyone positive: 28 of 50) | 41 of 50 |

On average, early beats pile up before an episode: their mean count per 5 minutes climbed from 9.2 to 19.6 over the half hour. But my best rule isn't statistically better than a coin flip on 28 people, it works minutes ahead, and only in people already known to have AFib. The 2001 entrants could submit several times; mine was scored once.

**The network against simple rules:**

![ROC curves of the network, two beat-timing models and an age-and-sex model on the test fold, with a zoom on the top-left corner where they differ](media/web/network-vs-baselines-roc.webp)

## Limits

- **Not a medical device.** It can't diagnose anything, and nothing here has been validated for clinical use.
- **One training archive, one era.** Every training ECG comes from one German source, recorded between 1989 and 1996 on one maker's machines. Georgia already shows that other hospitals can be harder.
- **Labels aren't ground truth.** They're cardiologists' report statements, and some contradict themselves.
- **Look-alikes.** Atrial flutter, pacemaker rhythms, extra beats and a slow P-to-QRS delay (first-degree AV block) cause most false alarms.
- **Ten seconds is a snapshot.** It only sees AFib that happens during the recording.
- **The harder questions are small.** The minutes-ahead result isn't significant, and the hidden-risk cohort has only 89 normal ECGs recorded before a person's first AFib ECG.
- **"Smartwatch-style" is an approximation.** The one-lead model uses lead I cut from hospital ECGs, not recordings from a watch.
- **Clean input.** In the stress test, damage that barely changed the ranking still broke a threshold set on clean ECGs, and the damage itself was synthetic.
- **Heatmaps are hints.** The P-wave test shows the network relies on P waves; it doesn't rule out other cues, like irregular beat timing.

## Built with

Python · PyTorch · NumPy · pandas · SciPy · scikit-learn · matplotlib · wfdb · Gradio · Hugging Face Spaces. Trained on 2 CPU cores, no GPU.

## Data and credits

- **PTB-XL** 1.0.3 (CC BY 4.0): Wagner P, Strodthoff N, Bousseljot R, Samek W, Schaeffter T. PTB-XL, a large publicly available electrocardiography dataset (version 1.0.3). PhysioNet (2022). https://doi.org/10.13026/kfzx-aw45 · Wagner P et al. PTB-XL, a large publicly available electrocardiography dataset. Scientific Data 7, 154 (2020). https://doi.org/10.1038/s41597-020-0495-6
- **Georgia and Chapman-Shaoxing**, via the PhysioNet/Computing in Cardiology Challenge 2021 (CC BY 4.0): Reyna M, Sadr N, Gu A, Perez Alday EA, Liu C, Seyedi S, Shah A, Clifford G. Will Two Do? Varying Dimensions in Electrocardiography: The PhysioNet/Computing in Cardiology Challenge 2021 (version 1.0.3). PhysioNet (2022). https://doi.org/10.13026/34va-7q14 · Zheng J et al. A 12-lead electrocardiogram database for arrhythmia research covering more than 10,000 patients. Scientific Data 7 (2020) · Perez Alday EA et al. Classification of 12-lead ECGs: the PhysioNet/Computing in Cardiology Challenge 2020. Physiological Measurement 41(12):124003 (2020).
- **PAF Prediction Challenge Database** (ODC Attribution License 1.0): Moody GB, Goldberger AL, McClennen S, Swiryn SP. Predicting the onset of paroxysmal atrial fibrillation: the Computers in Cardiology Challenge 2001. Computers in Cardiology 2001;28:113-116. https://doi.org/10.1109/CIC.2001.977604
- **PhysioNet:** Pollard T, Moody BE, Lehman L, et al. PhysioNet as a global platform for biomedical research. Nature Health (2026). https://doi.org/10.1038/s44360-026-00096-z
- **Benchmark:** Strodthoff N, Wagner P, Schaeffter T, Samek W. Deep learning for ECG analysis: benchmarks and insights from PTB-XL. IEEE Journal of Biomedical and Health Informatics 25(5):1519-1528 (2021). https://doi.org/10.1109/JBHI.2020.3022989
- **Heatmaps:** Draelos RL, Carin L. Use HiResCAM instead of Grad-CAM for faithful explanations of convolutional neural networks. arXiv:2011.08891 (2020).
- **AFib facts:** US Preventive Services Task Force, JAMA 2022;327(4):360-367, https://doi.org/10.1001/jama.2021.23732 · Joglar JA et al. 2023 ACC/AHA/ACCP/HRS guideline for the diagnosis and management of atrial fibrillation. Circulation 2024;149(1), https://doi.org/10.1161/CIR.0000000000001193 · Perez MV et al. Large-scale assessment of a smartwatch to identify atrial fibrillation. NEJM 2019;381:1909-1917, https://doi.org/10.1056/NEJMoa1901183

The figures show ECGs from these datasets, used under their licences.

## Layout

```
afib-ecg-explorer/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress entries, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      app screenshot and figures from the results
```
