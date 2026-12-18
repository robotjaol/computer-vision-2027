# computer-vision-2027

An open-source repo for the basic problems of computer vision. The goal is simple: help AI learn from what it sees, not from text that describes it.

Status: early draft, v0.1. Maintainer, release date, and license are still [x]. Apache-2.0 for code and CC BY 4.0 for docs and dataset cards are the likely picks.

---

## Why this repo exists

Most AI today learns about the world through text. An image gets turned into a label or a caption first, and the model learns from those words instead of from the image.

People don't learn this way. A baby follows faces, judges distance, and expects a ball to still be there behind a box, all before saying a single word. Seeing comes first. Language comes later.

Current vision models pay for this in four known ways.

- They take shortcuts. A model often leans on texture or background instead of shape (Geirhos et al., 2019 and 2020).
- They depend on labels. Every label is paid human work. Annotation cost per image: [x].
- They get worse outside the training data. ObjectNet (Barbu et al., 2019) shows accuracy dropping when the pose, angle, and background of an object change.
- They know little about 3D, motion, and cause and effect. Many benchmarks still use one still image.

## The bet

Models should learn what the world looks like from pixels, motion, and interaction. Language gets added on top, so people can talk to the model.

This is a bet, not a result. Three limits are worth stating up front.

People use language to learn too. The claim here is narrower: the base layer of seeing should not need text.

Models like CLIP, trained on image and text pairs, work well. This repo uses them as baselines and does not treat them as the opposition.

Nobody has shown that visual-first training always wins. The experiments in this repo are there to find out.

## Where computer vision should go

These are six directions, each with a way to check it.

**1. Learn from video and interaction, not labels.** Self-supervised work such as MAE (2021), DINOv2 (2023), and V-JEPA (2024) already points this way. Human labels stay for evaluation and fine-tuning. Check: a model trained without text reaches at least [x]% of the supervised baseline on [x], using less than [x]% of the labels.

**2. Test video and 3D, not only still images.** People see through time and movement (Gibson, 1979). Evaluation should cover depth, occlusion, and object permanence. Check: an internal benchmark for object permanence and depth ordering, scored with [x].

**3. Report robustness next to accuracy.** Top-1 accuracy on data that looks like the training set says little. Check: every model reports in-distribution and out-of-distribution accuracy, plus the gap.

**4. Look inside the model.** Does it encode shape and depth, or only texture? Probing tests should be part of every evaluation.

**5. Choose data with care.** A known source, a clear license, and written-down bias count for more than a bigger pile of images.

**6. Judge vision by what it lets a system do.** For robots and edge devices, report latency and power next to the benchmark score: [x] ms and [x] W on [x].

## Scope

In scope:

- Visual representation learning without text
- Tests for shortcuts, out-of-distribution data, 3D, and time
- Reproducible baselines, dataset cards, and evaluation protocols
- Tutorials for beginners

Out of scope for now:

- Large generative models
- Finished commercial products
- Any performance claim without a script that reproduces it

## Roadmap

| Phase | Focus | Output | Done when |
|-------|-------|--------|-----------|
| 0 | Setup | README, CONTRIBUTING, license, repo structure | All files exist and [x] people have reviewed them |
| 1 | Baselines | Supervised, CLIP-style, and self-supervised baselines on [x] | One command reproduces the results, run-to-run variance below [x] |
| 2 | Evaluation suite | Tests for shortcuts, OOD, depth, and time | At least [x] tests, each with a documented metric |
| 3 | Visual-first model | Representation experiments on video without text | Report with full ablations |
| 4 | Edge and action | Latency and power profile, a simple robotics demo | Report on device [x] |
| 5 | Release 1.0 | Technical report, model card, dataset card | [x] outside reviewers have signed off |

Target dates for each phase: [x]

## Repo layout

```text
computer-vision-2027/
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── docs/
│   ├── tutorials/        # learn from zero
│   ├── how-to/           # one task at a time
│   ├── reference/        # API, metrics, data formats
│   └── explanation/      # why things are built this way
├── datasets/             # dataset cards and download scripts, no raw data
├── baselines/            # models to compare against
├── models/               # visual-first experiments
├── evaluation/           # robustness, shortcut, 3D, and time tests
├── experiments/          # configs and logs, one folder per run
├── scripts/
└── tests/
```

The docs follow the Diataxis split: tutorials, how-to guides, reference, and explanation live in separate folders so they don't get mixed.

## Quick start

This section gets filled in once Phase 1 is done. The template:

```bash
git clone https://github.com/robotjaol/computer-vision-2027.git
cd computer-vision-2027
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/run_baseline.py --config experiments/baseline_[x].yaml
```

You should see metric [x] printed in the terminal and saved under `experiments/`.

You need Python [x], PyTorch [x], and a GPU with at least [x] GB of VRAM. A CPU-only run takes about [x] hours.

## How to contribute

1. Every claim comes with a script, a config, and a seed.
2. Say "better" only with a metric, a dataset, and a number next to it.
3. Write down failed experiments and negative results too.
4. Every dataset needs a source, a license, and notes on bias.
5. In docs, keep facts, guesses, and opinions apart.

The pull request flow, style guide, and issue templates go in `CONTRIBUTING.md` during Phase 0.

## How we'll know it works

| What | How to measure | Target |
|------|----------------|--------|
| Reproducibility | Share of experiments that outside people can reproduce | [x]% |
| Robustness | Accuracy gap between in-distribution and out-of-distribution data | Down from [x] to [x] |
| Label efficiency | Accuracy with [x]% of the labels versus full supervision | [x] |
| Adoption | Active contributors per quarter | [x] |
| Onboarding | Time for a beginner to run the first baseline | Under [x] minutes |

## Reading list

A place to start, not a full survey. Check the details of each paper before you cite it.

- Marr, D. (1982). *Vision*. MIT Press.
- Gibson, J. J. (1979). *The Ecological Approach to Visual Perception*.
- Deng et al. (2009). ImageNet: A large-scale hierarchical image database. CVPR.
- Krizhevsky, Sutskever, Hinton (2012). ImageNet classification with deep convolutional neural networks. NeurIPS.
- Geirhos et al. (2019). ImageNet-trained CNNs are biased towards texture. ICLR.
- Geirhos et al. (2020). Shortcut learning in deep neural networks. Nature Machine Intelligence.
- Barbu et al. (2019). ObjectNet: A large-scale bias-controlled dataset. NeurIPS.
- Dosovitskiy et al. (2020). An image is worth 16x16 words. ICLR 2021.
- Radford et al. (2021). Learning transferable visual models from natural language supervision. ICML.
- He et al. (2021). Masked autoencoders are scalable vision learners. CVPR 2022.
- Oquab et al. (2023). DINOv2: Learning robust visual features without supervision.
- Kirillov et al. (2023). Segment Anything. ICCV.
- Bardes et al. (2024). V-JEPA: Revisiting feature prediction for learning visual representations from video.

## Glossary

| Term | Meaning |
|------|---------|
| Self-supervised learning | The model learns from the structure of the data, with no manual labels |
| Shortcut learning | The model uses an easy pattern that doesn't match the real concept |
| Out-of-distribution (OOD) | Test data that differs from what the model trained on |
| Object permanence | Knowing an object still exists when it is hidden or out of frame |
| Probing | A small test on a model's internal features to see what they encode |
| Dataset card | A document that states a dataset's source, content, bias, and limits |

## Maintainer

Maintainer: [x]
Contact: [x]
Last updated: [x]
