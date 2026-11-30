# Neuron. — Interactive deep-learning lesson

A self-contained, video-style learning artifact for graduate students in ML/AI. It follows one numeric example through the artificial neuron, a nonlinear MLP, binary cross-entropy, backpropagation, and a full gradient step, then contrasts CNN, RNN/LSTM, and GAN mechanisms.

## What’s included

- **index.html** — one-file interactive lesson; no framework, build step, or external assets.
- **voiceover-script.md** — standalone narration text for recording or a separate editor.
- **storyboard.md** — scene timing, visual plan, questions, and production notes.
- Ten navigable scenes with chapter rail, progress indicator, back/next, and keyboard arrow navigation.
- Full voice-over transcript shown as readable on-screen text.
- Optional browser text-to-speech narration; voice and pronunciation depend on the viewer’s browser and OS.
- Optional low-volume ambient music synthesized in the browser. It is not an external music file.
- Pause-to-predict questions with immediate explanations.
- Responsive layout, semantic controls, and reduced-motion support.

## Preview locally

Open `index.html` in a modern browser. Press **Play voice-over** to hear the scene read aloud. Browser speech synthesis needs a user click and an available system voice. Use **Music on** to enable the optional ambient sound. The transcript stays visible if audio is unavailable or muted.

## Publish with GitHub Pages

1. Copy this folder into your repository, for example `docs/neural-networks-video/`.
2. In the repository’s **Settings → Pages**, choose the branch and `/docs` folder as the deployment source.
3. After GitHub Pages publishes, the lesson URL will look like `https://YOUR-USER.github.io/YOUR-REPO/neural-networks-video/`.
4. Link it from your README with `[Open the interactive lesson](YOUR-PAGES-URL)`.

To embed it in a separate portfolio site, use an iframe with the published URL:

```html
<iframe
  src="YOUR-PAGES-URL"
  title="Interactive deep-learning lesson"
  loading="lazy"
  style="width:100%;height:760px;border:0;border-radius:12px"
></iframe>
```

GitHub READMEs generally work best with a normal link or linked thumbnail; publish the page first, then link to it. This package has not been pushed to your GitHub account.

## Voice and music

This is a functional prototype, not a finished studio video. The browser voices are not embedded, so different viewers may hear different voices. For a consistent voice-over, record or generate narration from the transcript, then assemble it in Canva or another editor. The built-in ambient layer is deliberately soft and optional; replace it with music you have permission to distribute if you prefer a composed track. Keep speech intelligible and captions available.

If you later want a rendered MP4, use Canva or another video editor to assemble the storyboard and recorded narration. If you want graded pauses and question interactions on a hosted video, H5P Interactive Video is another route; the current GitHub Pages version already has lightweight questions built in.

## Learning design

The lesson pairs spoken explanation with equations, diagrams, and worked numbers. It adds active-recall prompts rather than relying on the idea that each learner has one fixed “learning style.” Questions are optional and can be used as pause points in a live lesson.

## Fact-checking the running example

For the binary classifier, the starting prediction is `p = sigmoid(1) = 0.7311`; with target `y=1`, binary cross-entropy is `0.3133`. With learning rate `0.1`, simultaneous updates to all network parameters yield `p ≈ 0.8466` and loss `≈ 0.1665` on that same training example. This is an arithmetic illustration, not evidence of generalization.

## Key references

- Goodfellow, Bengio & Courville, [Deep Learning, Chapter 6](https://www.deeplearningbook.org/contents/mlp.html).
- LeCun et al. (1998), [Gradient-based learning applied to document recognition](https://doi.org/10.1109/5.726791).
- Hochreiter & Schmidhuber (1997), [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735).
- Goodfellow et al. (2014), [Generative Adversarial Nets](https://papers.nips.cc/paper/2014/hash/f033ed80deb0234979a61f95710dbe25-Abstract.html).
- Vaswani et al. (2017), [Attention is All You Need](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html).
- Ho et al. (2020), [Denoising Diffusion Probabilistic Models](https://papers.neurips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html).
- Lahoti et al. (2026), [Mamba-3, ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8abd2043b71a074278d5f687947bff9c-Abstract-Conference.html).
- NIST, [Reducing Risks Posed by Synthetic Content](https://www.nist.gov/publications/reducing-risks-posed-synthetic-content-overview-technical-approaches-digital-content).
- C2PA, [Content Credentials Technical Specification 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html).

