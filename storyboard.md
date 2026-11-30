# Storyboard — “Follow the Signal”

**Audience:** Graduate students in machine learning / AI  
**Format:** Interactive, browser-hosted explainer; landscape-friendly; approx. 7–8 minutes including question pauses  
**Voice:** Curious, precise, calm; explain notation aloud, pause briefly before key results  
**Visual system:** White canvas, deep navy typography and signal paths, gold emphasis marks, and restrained cool-gray dividers; all diagrams are vector or live text so the math stays exact  
**Sound:** Optional low-level ambient bed; voice remains primary. Mute automatically when requested by the viewer. Captions/transcript remain on screen.

| Scene | Approx. time | Visual action | Core explanation / on-screen math | Interaction |
|---|---:|---|---|---|
| 1. The function | 0:00–0:30 | Signal travels through input → parameters → activation → prediction | A network is a parameterized function; architecture and learning are different choices | Start / choose narration and ambience |
| 2. One neuron | 0:30–1:14 | Weighted input tokens flow into a sum node | §z = w·x + b§; with §x=[1,2]§, §w=[.5,.25]§, §b=0§, §z=1§ | Predict §z§ before revealing the answer |
| 3. Nonlinearity + layers | 1:14–2:09 | ReLU and sigmoid curves; two hidden units light up | §h=ReLU(W₁x+b₁)=[1,0]§; output logit §z₂=1§; §σ(1)=.7311§ | Why is nonlinearity needed? |
| 4. Loss + backprop | 2:09–2:59 | Forward path in orange, gradients return in teal | §L=−ln(.7311)=.3133§; §∂L/∂z₂=p−y=−.2689§ | Predict which direction the logit should move |
| 5. Gradient update | 2:59–3:49 | Parameter values move by a small step; loss readout changes | §θ←θ−η∇L§, §η=.1§; same-example result: §p≈.8466§, §L≈.1665§ | What does the lower loss prove? |
| 6. CNN | 3:49–4:41 | Exact 2×2 filter slides over a 3×3 input | Feature map §[[0,2],[0,1]]§; explain shared weights and equivariance | Predict the top-right output cell |
| 7. RNN / LSTM | 4:41–5:34 | State moves between time steps | §hₜ=tanh(Wₓxₜ+Wₕhₜ₋₁+b)§; example §.964 → .447§ | Identify what a hidden state does and does not retain |
| 8. GAN | 5:34–6:24 | Generator sample passes to discriminator; real data enters too | Minimax objective; alternating updates; mode collapse and evaluation caveats | Which network learns real/fake? |
| 9. Beyond classics | 6:24–7:10 | A concise model-family map | CNN, RNN/LSTM, Transformer, diffusion, state-space, GAN: different inductive biases and costs | Compare one trade-off |
| 10. Ethics + takeaways | 7:10–8:00 | Consent, provenance, privacy, evaluation appear as final checks | Provenance is evidence of a content history, not a truth detector; assess privacy and context | End with a three-question reflection |

## Production notes

- Do not generate equations or diagrams with text-to-video; use vector/text overlays to preserve mathematical fidelity.
- For final distribution, replace the browser’s variable system voice with a recorded or consistently generated narration track if desired.
- Keep ambient music below speech, avoid lyrics, and provide a persistent mute control.
- Preserve the worked example’s numbers and note that the loss drop is on one training example only.
- The main artifact can be hosted as a static GitHub Pages page. A normal link works in a GitHub README; use an iframe only on a separate page that allows embeds.

