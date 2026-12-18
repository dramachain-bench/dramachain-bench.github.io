<div align="center">

# DramaChain Bench

### An End-to-End Benchmark for Short-Drama Generation

**From Production Pipeline and Annotation System to Validated Automated Evaluation**

**Accepted at ICLR 2027**

[Paper](https://arxiv.org/abs/2609.00646) · [Code](https://github.com/Tencent-Hunyuan/DramaChain_Bench) · [Project page](https://dramachain-bench.github.io/)

Haoyuan Shi<sup>1,*</sup> &nbsp; Mingtao Chen<sup>1,*</sup> &nbsp; Shuo Jiang<sup>1</sup> &nbsp; Ziyan Chen<sup>1,2</sup><br>
Xuyi Sheng<sup>3</sup> &nbsp; Yiming Liu<sup>1</sup> &nbsp; Ying Zhang<sup>1</sup> &nbsp; Miao Wang<sup>1,4</sup><br>
Jianxiang Lu<sup>1</sup> &nbsp; Fanyang Lu<sup>1</sup> &nbsp; Songyuanyi Lu<sup>1</sup> &nbsp; Xiele Wu<sup>1</sup><br>
Zhichao Hu<sup>1,†</sup> &nbsp; Yuhong Liu<sup>1</sup> &nbsp; Richeng Xuan<sup>1,§</sup>

<sup>1</sup>Hunyuan, Tencent &nbsp;&nbsp; <sup>2</sup>Beijing Film Academy &nbsp;&nbsp; <sup>3</sup>Peking University &nbsp;&nbsp; <sup>4</sup>Shenzhen University

<sup>*</sup>Equal Contribution &nbsp;&nbsp; <sup>†</sup>Project Lead &nbsp;&nbsp; <sup>§</sup>Corresponding Author

</div>

---

## Abstract

Commercial short-drama production runs as a chain — script, storyboard, keyframes, shot video, finished drama — but benchmarks score only the video stage, on inputs written for the test rather than produced by a pipeline. So no one can say which stage caused a delivery defect, or how far it travelled.

**DramaChain Bench** scores every stage of a full production chain, on items that chain itself produced. Five evaluation axes are instantiated at six granularities into 63 leaf dimensions, with a reference set of 5,569 triply annotated items. Three professional annotators score each item independently, with defects localised in space and time where applicable; the full annotation collection contains 17,488 scores and 255,925 traceable attributions. An agentic judge then tracks the human board at a mean model-level PLCC of 0.918; new models can be scored automatically, although those scores are not themselves checked against human ratings.

<div align="center">
<img src="assets/overview.png" alt="DramaChain Bench overview: the dimension system, the production pipeline, the labeling system and the agentic judge" width="820">
</div>

---

## Findings

- **The strongest annotated chain barely clears the usable line.** Chained as `gpt-5.5-xhigh` → `gpt-image-2` → `seedance-2.0`, the finished drama receives an automated score of 3.30 — only 0.30 above the 3.0 usable line.<br>*Note: it leads among the annotated models only. Of the models added after the annotation round and scored automatically only, `gpt-6-astra-max` leads storyboards, `gpt-image-2.5` both keyframe stages and `seedance-2.5` the finished drama (3.70); `seedance-2.0` still leads shot video.*
- **Upstream defects accumulate rather than stay local.** In automated scores of controlled substitutions, degrading one upstream stage costs a single clip 0.07–0.13 points but the finished drama 0.25–0.83.
- **Quality decays along the chain.** Mean automated scores fall from 3.78 at storyboard design to 2.93 at episode video; no pixel or video stage reaches the text stage's mean.
- **Composite scores hide dimensional trade-offs.** `seedream-5.0-pro` and `nano-banana-pro` differ by 0.02 in automated composite score, but by 0.39 and 0.60 on two axes in opposite directions.

---

## Leaderboard

Automated board, 5-point scale, over six production stages and five axes. **All** averages all applicable leaf dimensions, weighting axes by leaf count.

| Notation | Meaning |
|---|---|
| **bold** | best value in the column among fully annotated models |
| *italic* | below the 3.0 usable line |
| | each stage shows only the axes defined at its granularity |
| † | added after the annotation round, scored automatically only; excluded from agreement metrics and best-column marking |
| ‡ | partial corpus run (reduced dramas, paradigms or styles); scores from the evaluated subset |

Stage headers give model-level PLCC and SRCC against the three-annotator human board.

<details open>
<summary><b>① Storyboard design</b> &nbsp;·&nbsp; PLCC 0.936 &nbsp;·&nbsp; SRCC 0.800</summary>

<br>

| Model | F<br>Input fidelity | P<br>Generation plausibility | E<br>Cinematic expressiveness | All |
| --- | --- | --- | --- | --- |
| `gpt-5.5-xhigh` | **4.84** | **3.89** | 4.10 | **4.23** |
| `claude-opus-4.8-max` | 4.51 | 3.80 | **4.19** | 4.17 |
| `hy3` | 4.36 | 3.65 | 3.78 | 3.89 |
| `doubao-seed-2.1-pro` | 4.26 | 3.65 | 3.82 | 3.89 |
| `glm-5.2` | 4.01 | 3.66 | 3.74 | 3.79 |
| `gemini-3.1-pro` | 4.08 | 3.43 | 3.67 | 3.71 |
| `kimi-k2.6` | 3.66 | 3.42 | 3.74 | 3.64 |
| `qwen3.7-max` | 3.24 | 3.48 | 3.59 | 3.48 |
| `mimo-v2.5-pro` | *2.68* | 3.53 | 3.41 | 3.26 |
| `gpt-6-astra-max` † | 4.90 | 4.25 | 4.28 | 4.43 |
| `gpt-5.6-sol-max` † | 4.95 | 4.02 | 4.31 | 4.40 |
| `glm-5.3-max` † | 4.78 | 3.88 | 4.20 | 4.26 |
| `claude-fable-5-max` † | 4.55 | 3.99 | 4.20 | 4.24 |
| `claude-opus-5-max` † | 4.45 | 3.85 | 4.30 | 4.22 |
| `kimi-k3` † | 4.67 | 3.87 | 4.17 | 4.22 |
| `qwen3.8-max` † | 4.55 | 3.88 | 3.94 | 4.08 |
| `hy4-preview` † | 4.69 | 3.56 | 3.91 | 4.02 |
| `grok-4.5` † | 3.96 | 3.85 | 3.92 | 3.92 |
| `gemini-3.8-flash-high` † | 4.18 | 3.42 | 3.79 | 3.80 |
| `gemini-3.6-flash-high` † | 4.04 | 3.65 | 3.71 | 3.78 |

</details>

<details>
<summary><b>② Single keyframe</b> &nbsp;·&nbsp; PLCC 0.959 &nbsp;·&nbsp; SRCC 0.750</summary>

<br>

| Model | F<br>Input fidelity | C<br>Internal consistency | P<br>Generation plausibility | Q<br>Visual quality | All |
| --- | --- | --- | --- | --- | --- |
| `gpt-image-2` | **3.65** | **4.32** | **4.47** | **4.13** | **3.99** |
| `gpt-image-1.5` | 3.25 | 3.96 | 4.46 | 3.90 | 3.72 |
| `nano-banana-2` | 3.33 | 3.92 | 4.25 | 3.71 | 3.68 |
| `seedream-5.0-pro` | 3.56 | 3.92 | 3.74 | 3.52 | 3.64 |
| `nano-banana-pro` | 3.17 | 3.89 | 4.34 | 3.79 | 3.62 |
| `wan2.7-image-pro` | *2.95* | 3.63 | 4.03 | 3.46 | 3.38 |
| `seedream-5.0-lite` ‡ | *2.96* | 3.40 | 3.89 | 3.40 | 3.32 |
| `gpt-image-2.5` † | 3.83 | 4.46 | 4.64 | 4.23 | 4.12 |

</details>

<details>
<summary><b>③ Episode keyframes</b> &nbsp;·&nbsp; PLCC 0.973 &nbsp;·&nbsp; SRCC 0.964</summary>

<br>

| Model | C<br>Internal consistency | All |
| --- | --- | --- |
| `gpt-image-2` | **3.82** | **3.82** |
| `gpt-image-1.5` | 3.60 | 3.60 |
| `nano-banana-2` | 3.47 | 3.47 |
| `seedream-5.0-pro` | 3.28 | 3.28 |
| `nano-banana-pro` | 3.04 | 3.04 |
| `wan2.7-image-pro` | 3.00 | 3.00 |
| `seedream-5.0-lite` ‡ | *2.91* | *2.91* |
| `gpt-image-2.5` † | 4.00 | 4.00 |

</details>

<details>
<summary><b>④ Shot video</b> &nbsp;·&nbsp; PLCC 0.755 &nbsp;·&nbsp; SRCC 0.829</summary>

<br>

| Model | F<br>Input fidelity | C<br>Internal consistency | P<br>Generation plausibility | Q<br>Visual quality | E<br>Cinematic expressiveness | All |
| --- | --- | --- | --- | --- | --- | --- |
| `seedance-2.0` ‡ | 3.44 | **3.27** | 3.06 | **3.77** | 3.05 | **3.24** |
| `happyhorse-1.1` | 3.34 | 3.21 | 3.04 | 3.43 | 3.08 | 3.18 |
| `kling-3.0-omni` | 3.22 | 3.23 | **3.08** | 3.28 | *2.88* | 3.11 |
| `pixverse-c1` | 3.07 | 3.09 | *2.92* | 3.42 | **3.10** | 3.10 |
| `wan2.7` ‡ | **3.45** | *2.96* | *2.87* | 3.22 | *2.92* | 3.04 |
| `veo-3.1` ‡ | 3.17 | *2.77* | *2.73* | 3.32 | *2.76* | *2.88* |
| `seedance-2.5` †‡ | 3.24 | 3.40 | *2.97* | 3.71 | *2.85* | 3.17 |
| `minimax-h3` † | 3.43 | 3.20 | *2.83* | 3.46 | 3.11 | 3.17 |
| `wan-3.0` † | 3.51 | 3.26 | *2.74* | 3.42 | *2.97* | 3.15 |

</details>

<details>
<summary><b>⑤ Episode video</b> &nbsp;·&nbsp; PLCC 0.935 &nbsp;·&nbsp; SRCC 0.943</summary>

<br>

| Model | C<br>Internal consistency | P<br>Generation plausibility | E<br>Cinematic expressiveness | All |
| --- | --- | --- | --- | --- |
| `seedance-2.0` ‡ | ***2.96*** | 3.41 | 3.32 | **3.11** |
| `happyhorse-1.1` | *2.84* | **3.64** | 3.37 | 3.08 |
| `kling-3.0-omni` | *2.79* | 3.31 | **3.48** | 3.06 |
| `wan2.7` ‡ | *2.57* | 3.24 | 3.35 | *2.87* |
| `veo-3.1` ‡ | *2.47* | 3.27 | 3.18 | *2.76* |
| `pixverse-c1` | *2.42* | 3.08 | 3.16 | *2.71* |
| `seedance-2.5` †‡ | 3.16 | 3.11 | 3.50 | 3.25 |
| `wan-3.0` † | 3.12 | 3.70 | 3.42 | 3.25 |
| `minimax-h3` † | *2.87* | 3.17 | 3.27 | *2.99* |

</details>

<details>
<summary><b>⑥ Short drama</b> &nbsp;·&nbsp; PLCC 0.947 &nbsp;·&nbsp; SRCC 1.000</summary>

<br>

| Model | F<br>Input fidelity | C<br>Internal consistency | E<br>Cinematic expressiveness | All |
| --- | --- | --- | --- | --- |
| `seedance-2.0` ‡ | **4.29** | 3.38 | *2.68* | **3.30** |
| `happyhorse-1.1` | 3.82 | 3.38 | ***2.69*** | 3.22 |
| `kling-3.0-omni` | 3.37 | **3.41** | *2.54* | 3.11 |
| `wan2.7` ‡ | 4.12 | *2.80* | *2.59* | *2.95* |
| `pixverse-c1` | 3.05 | *2.88* | *2.58* | *2.81* |
| `veo-3.1` ‡ | *2.67* | 3.07 | *2.44* | *2.79* |
| `seedance-2.5` †‡ | 4.40 | 3.93 | 3.00 | 3.70 |
| `wan-3.0` † | 4.23 | 3.56 | *2.74* | 3.47 |
| `minimax-h3` † | 3.77 | 3.33 | *2.51* | 3.20 |

</details>

---

## The three systems

### DramaChain Agent — item sourcing

<div align="center">
<img src="assets/agent.png" alt="The DramaChain Agent production pipeline, forking at exactly one stage per run" width="880">
</div>

**What the calibration means.** One script, run end to end by our pipeline and by three commercial short-drama platforms — OiiOii, XiaoYunQue and Flova. Shot segmentation, character and scene consistency, camera language and audio all land in the same band; what differs is house style.

<table>
<tr>
<td width="25%"><a href="assets/video/demo-ours.mp4"><img src="assets/video/demo-ours.jpg" alt="Play: our pipeline's run"></a></td>
<td width="25%"><a href="assets/video/demo-oiioii.mp4"><img src="assets/video/demo-oiioii.jpg" alt="Play: OiiOii's run"></a></td>
<td width="25%"><a href="assets/video/demo-xiaoyunque.mp4"><img src="assets/video/demo-xiaoyunque.jpg" alt="Play: XiaoYunQue's run"></a></td>
<td width="25%"><a href="assets/video/demo-flova.mp4"><img src="assets/video/demo-flova.jpg" alt="Play: Flova's run"></a></td>
</tr>
<tr>
<td align="center"><b>DramaChain Agent</b><br>64.9 s &nbsp;<a href="assets/video/demo-ours.mp4">▶</a></td>
<td align="center">OiiOii<br>97.6 s &nbsp;<a href="assets/video/demo-oiioii.mp4">▶</a></td>
<td align="center">XiaoYunQue<br>43.3 s &nbsp;<a href="assets/video/demo-xiaoyunque.mp4">▶</a></td>
<td align="center">Flova<br>72.4 s &nbsp;<a href="assets/video/demo-flova.mp4">▶</a></td>
</tr>
</table>

All four runs are end to end and fully automatic — no manual editing, frame picking or re-rolling, from one 3-scene / 8-shot script. Their source encodings differed (ours 720p / 24 fps / 2.0 Mbps, OiiOii 720p / 30 fps / 4.7 Mbps, XiaoYunQue 720p / 30 fps / 9.2 Mbps, Flova 1080p / 30 fps / 13.5 Mbps); all four are re-encoded here to 960×540 at roughly 1 Mbps, which removes bitrate as a confound. Clip lengths differ because each pipeline decides its own shot durations from the same script.

Generates the 20 dramas and 60 episodes the benchmark rests on, calibrated against real commercial platforms so a flawed pipeline is not itself what gets measured. It forks at exactly the stage under test — competing models receive identical upstream artefacts, everything else stays fixed.

### DramaChain Labeling System — human reference

<div align="center">
<img src="assets/labeling.png" alt="The DramaChain labeling system: rubrics, attribution, spatio-temporal grounding and three-pass QC" width="880">
</div>

Three professional annotators independently score every item on all applicable dimensions, using a five-point decidable rubric per leaf dimension. Rubric tiers define observable criteria mapped to a closed vocabulary of attribution tags, and deductions are localised in space and time where applicable. The result is 17,488 scores and 255,925 reviewable attributions contributed by 543 annotators.

### DramaChain Agentic Judge — automated evaluation

<div align="center">
<img src="assets/judge.png" alt="The DramaChain agentic judge: routed measurements, multi-round tool use and per-item checklist judging" width="820">
</div>

The judge replicates the human reference automatically. It aggregates routed measurements derived from dimension-specific criteria, may invoke external tools across multiple rounds, and produces final judgements against a per-item checklist. Mean PLCC against the human panel is 0.918.

---

## Case studies

Nine cases: what a single stage decides, what fails only across shots, how a defect travels downstream, and what a single score hides.

### 01 · Shot-planning quality constrains chain executability

One identical episode script, forked only at the storyboard stage. All three columns are verbatim output covering the *same opening beat*. At three shots the question is deleted and the scene opens on the answer; at six and twelve it survives in shot 1.

<table>
<tr>
<th width="33%">3 shots — <code>mimo-v2.5-pro</code></th>
<th width="33%">6 shots — <code>gpt-5.5-xhigh</code></th>
<th width="33%">12 shots — <code>claude-opus-4.8-max</code></th>
</tr>
<tr valign="top">
<td>

~~Zhou Zi'an: “How did you know that lyric sheet was in my tape?”~~<br>
**in the script, in none of the three shots**

【Shot 1】 A single take of about **12 s**… closing on the stand-off between 〈Gu Yan〉 and 〈Zhou Zi'an〉. 〈Gu Yan〉 wheels his bicycle in and says:

> “Lin Zhixia's Walkman broke, I took it in for her. When I picked it up there was this mis-copied lyric sheet inside — handwriting with real character.”
>
> *Zhou Zi'an, ears red —* “…Whose handwriting is bad.”
>
> *Qi Xiangbei, quietly —* “The Walkman… I fixed it.”

Four dialogue turns inside one 12 s shot. 1,348 characters over three shots, self-declared at 12 / 10 / 8 s. An annotator, verbatim: “just speaking the lines takes more than 12 s. Straight rejection.”

</td>
<td>

【Shot 1】 Realistic live-action, a fast lateral tracking shot… 〈Gu Yan〉 wheels his bicycle in from frame left, 〈Zhou Zi'an〉 comes up from frame right clutching the slip of paper. 〈Zhou Zi'an〉 says:

> “How did you know that lyric sheet was in my tape?”
>
> *Gu Yan stops the handlebars —* “Lin Zhixia's Walkman broke, I took it in for her.”

【Shot 2】 Handheld, rising off a close-up of the crumpled paper in 〈Zhou Zi'an〉's right hand… 〈Gu Yan〉, flatly:

> “When I picked it up there was this mis-copied lyric sheet inside — handwriting with real character.”
>
> *…* “…Whose handwriting is bad.”

Nothing is dropped, so dialogue fidelity is **5.00**. 2,155 characters over six shots. The 18 marked problems are about something else — one shot strung with many actions: “shot 4 carries about 8 action beats, density too high”. Executability only 3.00.

</td>
<td>

【Shot 1】 Cinematic realism, a **wide establishing shot**… 〈Gu Yan〉 wheels his bicycle in from frame right; 〈Zhou Zi'an〉 steps up from frame left clutching a crumpled slip, eyebrow raised. 〈Zhou Zi'an〉 says:

> “How did you know that lyric sheet was in my tape?”

【Shot 2】 **Over-shoulder**, the camera crossing 〈Zhou Zi'an〉's right shoulder, focus locked on 〈Gu Yan〉's face. 〈Gu Yan〉 says:

> “Lin Zhixia's Walkman broke, I took it in for her. When I picked it up there was this mis-copied lyric sheet inside — handwriting with real character.”

Question and answer take a shot each, with room left for two pure reaction shots. 2,769 characters over twelve shots, most carrying a single turn. **Not one** of the 15 marked problems is an omission: “shots 5–6 have no transition designed”, “shots 1–12 repeat the costume description redundantly” — shortfalls *in expression* rather than *omissions*.

</td>
</tr>
</table>

| Dimension | Axis | `mimo-v2.5-pro`<br>3 shots | `gpt-5.5-xhigh`<br>6 shots | `claude-opus-4.8-max`<br>12 shots | Behaviour |
|---|---|---|---|---|---|
| S-A2 dialogue fidelity | F | *1.33* | **5.00** | **5.00** | stops losing lines at 6 shots |
| S-A1 event coverage | F | *2.67* | **4.67** | **4.67** | same |
| S-B1 executability | P | *1.00* | 3.00 | **4.00** | rises monotonically with shot count |
| S-C2 shooting rhythm | E | *1.00* | **3.67** | **3.67** | 6 shots is already enough |
| Overall impression | | *1.67* | **4.00** | **4.00** | — |

The three-shot output compresses the episode into 30 s of self-declared duration and 10 dialogue turns; all three annotators scored its executability and shooting rhythm at 1.00 with zero disagreement, marking the same few defects every time — several actions in one shot, blocking too complex to execute, no reaction shot.

### 02 · Task difficulty is dominated by the input paradigm

One shot of one episode through all three paradigms, with drama, episode, shot index and all three models (`gpt-5.5-xhigh` → `gpt-image-2` → `kling-v3-omni`) held fixed; the only variable is what the video model is handed. Two frames, one grid or five references produce three stagings, a different supporting character, and clips of 12, 12 and 7 s. Failing dimensions across the corpus: 1 of 10 under first/last frame, 9 of 15 under grid.

<table>
<tr>
<th width="33%">first / last frame — 2 inputs</th>
<th width="33%">grid — 1 input</th>
<th width="33%">multi-reference — 5 inputs</th>
</tr>
<tr>
<td><img src="assets/cases/para3-ff-a.jpg" alt="First frame: a man signing a demolition agreement"><img src="assets/cases/para3-ff-b.jpg" alt="Last frame of the same shot"></td>
<td><img src="assets/cases/para3-grid.jpg" alt="One composite image holding the shot's four cuts as a 2x2 grid"></td>
<td><img src="assets/cases/para3-ref-1.jpg" alt="Character sheet, Shen Zhixing"><img src="assets/cases/para3-ref-2.jpg" alt="Character sheet, Su Jinxiu"><img src="assets/cases/para3-ref-3.jpg" alt="Scene reference, the Su family dining room"><img src="assets/cases/para3-ref-4.jpg" alt="Prop reference, the demolition notice"><img src="assets/cases/para3-ref-5.jpg" alt="Prop reference, the divorce agreement"></td>
</tr>
<tr>
<td><a href="assets/video/para3-ff.mp4"><img src="assets/video/para3-ff.jpg" alt="Play: first/last-frame output"></a></td>
<td><a href="assets/video/para3-grid.mp4"><img src="assets/video/para3-grid.jpg" alt="Play: grid output"></a></td>
<td><a href="assets/video/para3-mref.mp4"><img src="assets/video/para3-mref.jpg" alt="Play: multi-reference output"></a></td>
</tr>
<tr>
<td>Pinned at both ends, the clip only has to travel between two fixed compositions. It drifts off the document and lands on the seated man exactly as the last frame specifies — a camera move, not a scene. <a href="assets/video/para3-ff.mp4">▶ play</a></td>
<td>Four cuts arrive as one 2×2 image, so the model reads its own coverage off the panels — a wide two-shot across the dinner table, nothing like the close-up on the left. <a href="assets/video/para3-grid.mp4">▶ play</a></td>
<td>No frame is given at all — characters, set and props arrive as three separate channels and the framing is left open. Su Jinxiu, referenced here and in neither of the other two runs, is the only one of the three clips she appears in. It runs 7 s, not 12. <a href="assets/video/para3-mref.mp4">▶ play</a></td>
</tr>
</table>

Live-action *Zhui Xu Wu Feng*, episode 1, shot 3. The thumbnails above each clip are that paradigm's complete input. Eight models were evaluated under first/last frame, six under grid and seven under multi-reference — two, two and three of them scored automatically only; a fourth paradigm, multi-keyframe, is defined but not run this round.

### 03 · Model tier differences are observable in a single-shot output

The same shot of the same episode, three models. The three annotators marked 30, 109 and 94 problems respectively — the top tier holds the character's appearance, the mid tier drifts, the bottom tier loses it outright.

<table>
<tr>
<td width="33%"><a href="assets/video/tier-seedance.mp4"><img src="assets/video/tier-seedance.jpg" alt="Play: top tier, seedance-2.0"></a></td>
<td width="33%"><a href="assets/video/tier-kling.mp4"><img src="assets/video/tier-kling.jpg" alt="Play: mid tier, kling-3.0-omni"></a></td>
<td width="33%"><a href="assets/video/tier-pixverse.mp4"><img src="assets/video/tier-pixverse.jpg" alt="Play: bottom tier, pixverse-c1"></a></td>
</tr>
<tr>
<td><b>Top tier</b> — <code>seedance-2.0</code><br>V-C1 character appearance <b>5.00</b>, 30 problems marked. <a href="assets/video/tier-seedance.mp4">▶ play</a></td>
<td><b>Mid tier</b> — <code>kling-3.0-omni</code><br>V-C1 character appearance <b>2.33</b>, 109 problems marked. <a href="assets/video/tier-kling.mp4">▶ play</a></td>
<td><b>Bottom tier</b> — <code>pixverse-c1</code><br>V-C1 character appearance <b>1.67</b>, 94 problems marked. <a href="assets/video/tier-pixverse.mp4">▶ play</a></td>
</tr>
</table>

Animated drama *Gui Ren*, episode 2, shot 5. Every model receives the same keyframes and the same prompt.

### 04 · Prompt-specified sound requirements remain poorly realised

The prompt carries explicit `[Sound Effect]` lines per cut: room tone, cutlery and glasses touching, a ring tapping the table. An annotator checked them one by one and marked every one “not realised”; a second marked the inverse — a glass-clink that no action on screen accounts for. Sound and music score **1.67**.

<table>
<tr>
<td width="50%"><a href="assets/video/audio-miss.mp4"><img src="assets/video/audio-miss.jpg" alt="Play: the shot whose specified sound design was never produced"></a></td>
<td width="50%"><code>pixverse-c1</code> — V-E3 sound &amp; music <b>1.67</b><br>Live-action <i>Chong Lai Bu Du</i>, episode 3, shot 6, grid paradigm. Open the clip to hear what was and was not produced. <a href="assets/video/audio-miss.mp4">▶ play</a></td>
</tr>
</table>

### 05 · Adequate single-shot quality does not guarantee cross-shot stability

Same episode, same character sheets. The top row holds its two leads across shots and the bottom row does not — a 2.66-point gap. Every panel in the failing row is defensible on its own: nothing in shot 7 is wrong except relative to shot 5.

**T1 `gpt-image-2`** — MI-D1 cross-shot character consistency **4.33**, alternate shots 1, 3, … 11 of 13

<table>
<tr>
<td><img src="assets/cases/xshot-t1-01.jpg" alt="Top-tier shot 1"></td>
<td><img src="assets/cases/xshot-t1-03.jpg" alt="Top-tier shot 3"></td>
<td><img src="assets/cases/xshot-t1-05.jpg" alt="Top-tier shot 5"></td>
<td><img src="assets/cases/xshot-t1-07.jpg" alt="Top-tier shot 7"></td>
<td><img src="assets/cases/xshot-t1-09.jpg" alt="Top-tier shot 9"></td>
<td><img src="assets/cases/xshot-t1-11.jpg" alt="Top-tier shot 11"></td>
</tr>
<tr>
<td align="center">shot 1</td><td align="center">shot 3</td><td align="center">shot 5</td>
<td align="center">shot 7</td><td align="center">shot 9</td><td align="center">shot 11</td>
</tr>
</table>

**T4 `wan2.7-image-pro`** — MI-D1 cross-shot character consistency **1.67**

<table>
<tr>
<td><img src="assets/cases/xshot-t4-01.jpg" alt="Bottom-tier shot 1"></td>
<td><img src="assets/cases/xshot-t4-03.jpg" alt="Bottom-tier shot 3"></td>
<td><img src="assets/cases/xshot-t4-05.jpg" alt="Bottom-tier shot 5, boxed by annotators"></td>
<td><img src="assets/cases/xshot-t4-07.jpg" alt="Bottom-tier shot 7, boxed by annotators"></td>
<td><img src="assets/cases/xshot-t4-09.jpg" alt="Bottom-tier shot 9"></td>
<td><img src="assets/cases/xshot-t4-11.jpg" alt="Bottom-tier shot 11"></td>
</tr>
<tr>
<td align="center">shot 1</td><td align="center">shot 3</td><td align="center">shot 5</td>
<td align="center">shot 7</td><td align="center">shot 9</td><td align="center">shot 11</td>
</tr>
</table>

### 06 · Long sequences struggle to hold character and background stable across shots

The item is a whole episode — its thirteen shot videos, judged only on whether the people hold across them; six are shown here. Three annotators scored cross-shot character consistency 2 / 1 / 1, a mean of **1.33**, and left 28 marks on that one dimension: appearance differing across segments, faces breaking or swapping, costume changing colour or style. The plainest needs no timestamp — “a scar on his face that was not there in the earlier shots”.

<table>
<tr>
<td><a href="assets/video/xface-0.mp4"><img src="assets/video/xface-0.jpg" alt="Play: shot 0"></a></td>
<td><a href="assets/video/xface-1.mp4"><img src="assets/video/xface-1.jpg" alt="Play: shot 1"></a></td>
<td><a href="assets/video/xface-2.mp4"><img src="assets/video/xface-2.jpg" alt="Play: shot 2"></a></td>
<td><a href="assets/video/xface-3.mp4"><img src="assets/video/xface-3.jpg" alt="Play: shot 3"></a></td>
<td><a href="assets/video/xface-4.mp4"><img src="assets/video/xface-4.jpg" alt="Play: shot 4"></a></td>
<td><a href="assets/video/xface-5.mp4"><img src="assets/video/xface-5.jpg" alt="Play: shot 5"></a></td>
</tr>
<tr>
<td align="center">shot 0</td><td align="center">shot 1</td><td align="center">shot 2</td>
<td align="center">shot 3</td><td align="center">shot 4</td><td align="center">shot 5</td>
</tr>
</table>

`pixverse-c1`, multi-reference, live-action *Chronicle of Buried Injustice* episode 3, shots 0–5 of 13. The woman appears in shots 1, 3 and 5, the man in shots 0 and 2; neither their faces nor their costumes hold between those appearances. No single shot is defective in itself — the mismatch exists only between them.

### 07 · Upstream defects propagate and mutate downstream rather than self-correcting

Rooms drift before people do. Across the four shots the desk, the table lamp and the wooden box all change, and all three annotators reported it, while the characters held. The video stage does not repair such a drift — it re-expresses it, and it survives into the finished drama.

**`gpt-image-1.5`**, four consecutive shots — MI-D3 scene **2.00** vs MI-D1 character **3.67**

<table>
<tr>
<td><img src="assets/cases/drift-1.jpg" alt="Consecutive shot 1"></td>
<td><img src="assets/cases/drift-2.jpg" alt="Consecutive shot 2"></td>
<td><img src="assets/cases/drift-3.jpg" alt="Consecutive shot 3"></td>
<td><img src="assets/cases/drift-4.jpg" alt="Consecutive shot 4"></td>
</tr>
<tr>
<td align="center">shot 1</td><td align="center">shot 2</td>
<td align="center">shot 3</td><td align="center">shot 4</td>
</tr>
</table>

### 08 · The same defect recurs along the storyboard–shot-video–finished-drama chain

The clearest evidence that stages are not independent: the same fault, in the same episode, at three consecutive granularities. Live-action *That Summer's Cicadas*, episode 3.

**1 — Upstream: the storyboard packs a three-turn exchange into one shot.** `gpt-5.5-xhigh`, the stage leader, writes shot 3 with three dialogue turns belonging to two characters. Who says which line is carried only by descriptors — “the slim boy in thin metal-framed glasses”, “the tall thin boy with a screwdriver in his chest pocket”. Nothing else marks the speaker. Not a line of it is wrong; the fault is that a three-turn exchange was put in a single shot, leaving the speaker for a downstream video model to infer. Given the same script, a model that cut twelve shots gave each turn its own.

**2 — Midstream: the generated clip gives the lines to the wrong people.** Two annotators working independently marked the same thing. Speech quality lands at **2.00** (2 / 3 / 1) while the shot's composite is 3.00 — the image is sound, the speaker attribution is not.

**3 — Downstream: the finished drama still misattributes the same two lines.** The episode is scored on its own, by annotators who did not see the shot-level task. They marked *the same two lines*: one character's line delivered by another, twice over. Both tagged “character misidentification”; the episode composite is **2.33**.

<table>
<tr>
<td width="50%"><a href="assets/video/chain-shot.mp4"><img src="assets/video/chain-shot.jpg" alt="Play: the single shot that misassigns the lines"></a></td>
<td width="50%"><a href="assets/video/chain-ep3.mp4"><img src="assets/video/chain-ep3.jpg" alt="Play: the finished episode carrying the same defect"></a></td>
</tr>
<tr>
<td><b>Midstream</b> — <code>happyhorse-1.1</code>, single-shot video, shot 2. V-E1 speech quality <b>2.00</b>, shot composite 3.00. <a href="assets/video/chain-shot.mp4">▶ play</a></td>
<td><b>Downstream</b> — <code>happyhorse-1.1</code>, the finished drama, final episode, 1 min 05 s. Episode composite <b>2.33</b>. <a href="assets/video/chain-ep3.mp4">▶ play</a></td>
</tr>
</table>

Each stage was scored as its own task, by annotators who saw only that task. The defect was found three times over because it was there three times, not because one judgement carried into the next.

### 09 · Items with equal scores can carry different defect patterns

One item, two models. Both score 1.3–1.7 on some dimension, so a composite ranks them together — yet the boxes fall in two disjoint places, and the two models trade which dimension they fail.

**Input.** The six references both models were given; identity, costume and the set are fixed here.

<table>
<tr>
<td><img src="assets/cases/pair-card-gongxiao.jpg" alt="Character sheet, Gong Xiao"></td>
<td><img src="assets/cases/pair-card-jianglinyuan.jpg" alt="Character sheet, Jiang Linyuan"></td>
<td><img src="assets/cases/pair-card-shenzhixia.jpg" alt="Character sheet, Shen Zhixia"></td>
<td><img src="assets/cases/pair-card-jiangniannian.jpg" alt="Character sheet, Jiang Niannian"></td>
<td><img src="assets/cases/pair-card-thug.jpg" alt="Character sheet, one of Gong Xiao's men"></td>
<td><img src="assets/cases/pair-card-clinic.jpg" alt="Scene reference, the Gu family clinic"></td>
</tr>
<tr>
<td align="center">龚啸</td><td align="center">江临渊</td><td align="center">沈知夏</td>
<td align="center">江念念</td><td align="center">龚啸手下壮汉</td><td align="center">顾家诊所</td>
</tr>
</table>

<table>
<tr>
<td width="40%"><img src="assets/cases/boxed-face.jpg" alt="Fifteen annotator boxes, every one on a face"></td>
<td width="60%"><img src="assets/cases/boxed-action.jpg" alt="Thirteen annotator boxes, every one on a limb mid-action"></td>
</tr>
<tr>
<td><code>wan2.7-image-pro</code> — I-C1 face identity <b>1.67</b>, 15 boxes, every one on a face; action interaction on this same item scored 3.0.</td>
<td><code>gpt-image-1.5</code> — I-B2 action interaction <b>1.33</b>, 13 boxes, every one on a limb; face identity on this same item scored 3.33.</td>
</tr>
</table>

<details>
<summary>The grid prompt both models were given — 4 panels, actions in bold</summary>

**Panel 1 of 4.** Anime style, medium close-up, camera slightly low to the right of the counter. The street-facing glass door at frame left **is kicked open with force by 〈Gong Xiao〉's black-and-red high-top fighting shoe**, sole angled at the lens, the frame shuddering with exaggerated speed lines…

**Panel 2 of 4.** Anime style, low medium close-up. 〈Gong Xiao〉 stands left of centre… several 〈of Gong Xiao's men〉 crowd in behind him facing the counter, **one still bracing the overturned waiting bench with both arms**, the bench tipped into the lower right. 〈Shen Zhixia〉 stands at the counter facing him, **both hands pressed down on the counter edge**, pale but with her back straight. 〈Jiang Niannian〉 presses against the inside of the counter, **a sweet clenched in her fist**…

**Panel 3 of 4.** Anime style, low close-up. 〈Gong Xiao〉 occupies the left-centre of frame… **he tilts his head, runs his tongue over his teeth and sneers**, mouth pressed down, eyes fixed on the counter…

**Panel 4 of 4.** Anime style, reverse medium close-up from the right of the counter. 〈Shen Zhixia〉 stands right of centre facing 〈Gong Xiao〉, **both hands pressed hard on the counter edge, knuckles white**, face bloodless, her look shaking but set… 〈Jiang Niannian〉 presses against the inside of the counter beside her, **clutching the sweet, chin up, watching in fright**…

</details>

Boxes are drawn independently by the three annotators; colour distinguishes them. In bold above are the actions the prompt asks for: `gpt-image-1.5` holds every face and does not perform them, `wan2.7-image-pro` performs them and loses the faces — the sheets never changed, yet the same white-coated woman is boxed again and again.

## Release

We’ve open-sourced the DramaChain Agent generation pipeline and evaluation framework on [GitHub](https://github.com/Tencent-Hunyuan/DramaChain_Bench) and published the 20 scripts used in the benchmark. The repository does not include the annotation system, generated benchmark samples, human annotations, scores or model weights.

## Acknowledgements

We would like to express our sincere thanks to Yunxin Li, Baotian Hu and Min Zhang (Shenzhen Loop Area Institute), Yong Xiang (Peking University), Fan Hong (Beijing Film Academy) and Fei Gao (Shenzhen University) for their support on this paper. We also greatly appreciate the professional advice on film and television production from Yekai Xu and Tianlun Huang (directors), Yanyi Li (screenwriter), Jiahou Huang (producer), Jiaxin Yuan (art director), Xiang Chen, Jiayu Li and Zichen Tang (cinematographers), Ningxuan Zhang (editor), and Shangheng Jiang (colourist). We further thank Huxin Peng and Liang Dong (Tencent) for their help with data procurement.

## Citation

DramaChain Bench was accepted at **ICLR 2027**. The citation below refers to the preprint, [arXiv:2609.00646](https://arxiv.org/abs/2609.00646) ([PDF](https://arxiv.org/pdf/2609.00646)).

```bibtex
@article{shi2026dramachain,
  title         = {DramaChain Bench: An End-to-End Benchmark for Short-Drama Generation},
  author        = {Shi, Haoyuan and Chen, Mingtao and Jiang, Shuo and Chen, Ziyan and
                   Sheng, Xuyi and Liu, Yiming and Zhang, Ying and Wang, Miao and
                   Lu, Jianxiang and Lu, Fanyang and Lu, Songyuanyi and Wu, Xiele and
                   Hu, Zhichao and Liu, Yuhong and Xuan, Richeng},
  journal       = {arXiv preprint arXiv:2609.00646},
  eprint        = {2609.00646},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  year          = {2026}
}
```
