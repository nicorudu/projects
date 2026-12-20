# Build log — AFib ECG Explorer

Newest first, one entry per build step. A research demo, not a medical device.

## Step 12 · The walkthrough video

The walkthrough is out on YouTube: [I Built an AI That Scores ECGs for AFib. Then I Tried to Break It](https://www.youtube.com/watch?v=XgS-LdiXdfQ). Seven minutes: the app reading real ECGs, how it's built, how well it does, and what breaks it.

## Step 11 · Stress test: messy ECGs

Real recordings are messier than PTB-XL's hospital ECGs, so I damaged the 2,098 test ECGs on purpose and scored them again with the unchanged 12-lead model: white noise, a wandering baseline, flat leads, only some of the leads, half or double the gain, only the first 5 seconds. Nothing was retrained.

The ranking survived moderate damage: AUROC 0.981 or higher with noise up to 0.1 mV, wander up to 0.5 mV or up to 6 flat leads. A fixed threshold didn't: with 0.2 mV of noise, the balanced threshold's sensitivity fell from 0.901 to 0.500, because damage shifts the scores. Fed lead I alone, the 12-lead model scored only 0.735 (95% CI 0.687–0.784), while the network trained on lead I scores 0.989. So a device with fewer or noisier leads needs its own model and its own threshold. The damage is synthetic; next is training on damaged copies and choosing thresholds on noisy validation ECGs.

![For each kind of damage: AFib AUROC with 95% CI (left) and sensitivity and specificity at the balanced threshold (right)](media/web/stress-test.webp)

## Step 10 · The one-lead model at the two outside hospitals

The lead-I model went through the same test as the 12-lead one: unchanged, with its own threshold from PTB-XL, on the same ECGs from Georgia and Chapman-Shaoxing. AUROC 0.927 (95% CI 0.912–0.942) in Georgia and 0.981 (0.979–0.984) in China, against 0.936 and 0.990 with twelve leads. One lead ranks AFib almost as well as twelve, and Georgia is again the harder site. It hasn't been through the head-to-head with the baselines or the saliency analysis yet.

![ROC curves at the three sites for the 12-lead model (left) and the one-lead model (right)](media/web/other-hospitals-roc.webp)

## Step 9 · One lead, and five diagnostic groups

Two more networks with the same recipe. One reads only lead I, the single lead a smartwatch-style device records, to see how much is lost without the other eleven. The other sorts 12-lead ECGs into five diagnostic groups: normal, heart attack, ST/T changes, conduction disturbance and thickened heart muscle. Both were capped at fewer epochs than the published benchmark uses, because they train on 2 CPU cores.

From lead I alone, the AFib AUROC on the test fold is 0.989 (95% CI 0.982–0.995), close to the 12-lead model's 0.990. The diagnostic model reaches a macro AUROC of 0.930 (0.922–0.936) over the five groups, level with the benchmark's 0.930 for its ResNet, with different settings.

## Step 8 · Hidden risk in normal-rhythm ECGs

The question big hospital studies asked, on a small public dataset: does a normal-rhythm ECG carry hints that the same person has AFib on another day? The cohort is built: 238 normal-rhythm ECGs from 156 people who have an AFib ECG at another visit (89 of them recorded before the person's first AFib ECG, a median of 14 days before), against 3,800 normal-rhythm ECGs from 1,721 people with at least two ECGs and never any AFib. Age alone explains a lot here, so every model has to beat an age-and-sex model, and every analysis is repeated in age- and sex-matched subsets. The AF detectors are cross-fitted: five smaller networks, each trained without the patients it scores, so no ECG gets a score from a network that saw that person.

The answer is a weak yes, with caveats. Matched for age and sex, the detector's score alone separated the 89 pre-AF normal ECGs from 778 matched control ECGs with AUROC 0.609 (95% CI 0.539–0.673), where age and sex alone scored 0.503. Without matching, age and sex did most of the work: adding the detector's score moved the AUROC by +0.021 (−0.008 to +0.049). Scored per patient, the matched result was 0.559 (0.488–0.631), close to chance. Most of that came from ECGs recorded within 30 days of the first AFib ECG (0.638, 0.566–0.713, 55 ECGs); for the 34 recorded 30 or more days before, it was 0.560 (0.439–0.676), an interval that also includes chance. It points the same way as the big studies, on a cohort far too small to claim more.

![Flow chart of the hidden-risk cohort: from 21,799 PTB-XL ECGs to 238 normal-rhythm ECGs of 156 people with AFib on another visit, and 3,800 control ECGs of 1,721 people, with the age- and sex-matched subsets](media/web/hidden-risk-cohort.webp)

![AUROC with 95% intervals for five feature sets in seven hidden-risk analyses, and each one's gain over age and sex: small gains once groups are matched for age and sex, little or none without matching](media/web/hidden-risk-auroc.webp)

## Step 7 · The demo app

A Gradio app that draws an ECG on paper, shades the moments the AFib score came from, and compares the score with two thresholds in careful wording: "above the screening threshold", never a diagnosis. Six test ECGs to try (normal, AFib, atrial flutter, a heart-attack pattern, one extra beat, a noisy recording), or upload a CSV, NumPy or WFDB file; every conversion it makes to the upload is listed next to the result. A build script assembles the folder for a free Hugging Face Space.

The first heatmap I tried, Grad-CAM, came out blank on this network. That turned into its own finding in the next step.

![The app reading a test ECG labelled AFib: score, thresholds, the shaded 12-lead ECG, and the rhythm and diagnostic-group scores (current version)](media/web/app-afib-example.webp)

## Step 6 · What the network looks at

Grad-CAM was empty for 88 of 137 AFib ECGs the network was confident about. Not a bug: the network takes the maximum over time, and Grad-CAM averages that evidence away. HiResCAM, a small change, gives faithful maps, and they suggested the network checks the place where a P wave should be. So I tested it: erasing the P waves of 277 normal ECGs raised their median AFib score from 0.00003 to 0.285 and pushed 112 of them over the balanced threshold, while erasing a piece of the T wave did almost nothing.

![AFib score of 277 normal ECGs before and after erasing their P waves or part of their T waves](media/web/p-wave-erasure.webp)

## Step 5 · Two hospitals it never saw

The 12-lead model, unchanged, with thresholds fixed on PTB-XL, on 10,292 ECGs from Georgia, USA, and 10,247 from Chapman-Shaoxing, China. In China it ranked AFib as well as at home (AUROC 0.990); in Georgia it dropped to 0.936. Part of that is the labels: 40 of Georgia's 568 AFib ECGs also carry a label that can't be true on the same strip, and without them AUROC is 0.949. In China most false alarms were other fast atrial rhythms such as atrial flutter, which the training data barely contains. At both sites the probabilities ran too high.

![ROC curves at the three sites; the current figure also shows the one-lead model from Step 10](media/web/other-hospitals-roc.webp)

## Step 4 · The 30 minutes before an episode

The 2001 PhysioNet challenge: 30-minute Holter recordings from people whose AFib comes and goes. Early beats pile up before an episode (their mean per 5 minutes climbs from 9.2 to 19.6). I froze my rules before reading the published test answers and scored once: right for 19 of 28 people, against 22 of 28 for the best 2001 entry (unofficial). With p = 0.087, that isn't distinguishable from a coin flip.

![Early beats per 5 minutes climbing toward AFib onset](media/web/early-beats-before-afib.webp)

## Step 3 · The network, against simple rules

A 1D ResNet on 12 leads, trained on random 5-second crops for 16 epochs on 2 CPU cores. On 2,098 test ECGs it never saw: AFib AUROC 0.990 (95% CI 0.978–0.997), and an average of 0.967 over all 12 rhythm types, near the published benchmark's 0.946 for its ResNet and 0.965 for its ensemble, with different settings. Against the beat-timing baseline the AUROC gain is small (+0.0089), but to catch the same 137 AFib ECGs the network raises 12 false alarms where the baseline raises 75. If 2% of 1,000 people had AFib, it would catch about 18, miss 2 and raise about 7 false alarms at the balanced threshold.

![ROC curves of the network and the baselines](media/web/network-vs-baselines-roc.webp)

![Four icon arrays of 1,000 people each, at the balanced and screening thresholds, with AFib in 7.2% of people (as in the test fold) or an assumed 2%: caught, missed, false alarms and correctly left alone](media/web/per-1000-people.webp)

## Step 2 · A simple baseline to beat

Ten numbers per ECG about how regular the heartbeat is, from a beat detector checked against the cardiologists' heart-rate labels, then logistic regression and gradient boosting. Gradient boosting reaches AUROC 0.979 on the test fold; age and sex alone, with no ECG, reach 0.768. Its weak spot is false alarms: extra beats and noise make a normal rhythm look irregular.

## Step 1 · The data, and why accuracy lies

PTB-XL: 21,799 public 12-lead ECGs from 18,869 people, split by person using the dataset's official folds, so nobody is in both training and test data. About 7 in 100 ECGs show AFib, so a "model" that always says "no AFib" is 93.08% accurate and useless. Everything after this is judged by AUROC, sensitivity, specificity and false alarms instead.

![Lead II of a normal and an AFib ECG with the gaps between beats](media/web/sinus-vs-afib-rhythm-strip.webp)
