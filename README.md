<div align="center">

# `rohith.` — a portfolio that behaves like a model

```python
>>> model = RohithSingh.from_pretrained("kgrcet/btech-aiml-2027")
>>> model.generate()
```

### [rohithsing.github.io/Portfolio](https://rohithsing.github.io/Portfolio/)

Final-year B.Tech CSE (AI & ML) student in Hyderabad · co-author, IEEE CCIC 2026 · looking for AI/ML, GenAI and data roles

[GitHub](https://github.com/rohithsing) · [LinkedIn](https://linkedin.com/in/rohithsing) · [Résumé](assets/Rohith_Singh_Resume.pdf) · [IEEE paper](https://ieeexplore.ieee.org/document/11486116)

</div>

---

Each section of the site takes one idea from machine learning and turns it into something you can click, drag or break. The projects come with small working demos instead of screenshots.

## One slider for the whole site

The header has a temperature slider, the same setting that controls how random a language model's output is.

| Temperature | Mode | What changes |
|---|---|---|
| `0.0` | formal | Short, direct copy for recruiters |
| `0.7` | balanced | The default |
| `2.0` | playful | Jokes, emoji, and a chatbot that asks for chai |

The slider rewrites the page copy, changes how the "describe me" sampler picks words, sets the tone of the contact chat and adds noise to the name in the hero.

## Sections

| # | Section | ML idea | What you can do |
|---|---|---|---|
| 00 | Hero | Diffusion | The name is drawn by reverse diffusion, starting from `t = 1000`. Moving the cursor across it adds noise back |
| 01 | `model_card` | Next-token sampling | A small language model describes me one word at a time. Pick each next word yourself, or press *sample* and let the temperature choose |
| 02 | `embed(projects)` | Live inference | Each project has a working demo, listed below |
| 03 | `loss.backward()` | Backprop | Experience and skills drawn as a neural network. Hover a skill to send its gradient back to every project that used it. Scrolling runs each role forward into its skills |
| 04 | `path` | Training run | A timeline of how I got here |
| 05 | Checkpoints | Saved weights | 14 certificates. Each card takes its issuer's colour on hover and opens a viewer with the PDF and a verification link |
| 06 | `talk` | Chat model | A scripted assistant asks your name and why you're here, then drafts a first message you can edit and send by email or WhatsApp |

## Projects and their demos

| Project | Demo on the site | Result | Links |
|---|---|---|---|
| Automated Personality Assessment (XGBoost + SMOTE) | Drag the points and watch the predicted Big Five type change | 89.54% accuracy, published on IEEE Xplore | [paper](https://ieeexplore.ieee.org/document/11486116) · [code](https://github.com/rohithsing/personality-assessment-system) |
| 5G/6G Spectrum Allocation (Dueling Double DQN) | Put a licensed user on a channel and watch the RL agent avoid it while a fixed scheduler collides | 0.0% collisions, up to 40% more throughput than the fixed scheduler | [demo](https://5g-spectrum-simulator.streamlit.app/) · [code](https://github.com/rohithsing/5g-spectrum-simulator) |
| X-Ray Enhancement (modified ESRGAN) | Slide between the low-res input and the GAN output | 34.77 dB PSNR, 0.926 SSIM | [code](https://github.com/rohithsing/X-Ray-Enhancement) |
| Cognify (LLMs + diffusion) | Pick a topic and a level to get a learning track | Adaptive learning platform | [live](https://cognify.ourspaces.net/) · [code](https://github.com/rohithsing/Cognify) |
| Chiron AI (Groq LLM) | Tap a question to ask the health assistant | Symptom and drug-interaction checker | [live](https://chiron-ai.onrender.com/) · [code](https://github.com/rohithsing/Chiron-AI) |

Under each project, *trace skills ↓* scrolls to the network and runs that project forward into the skills it used.

## How it's built

Plain HTML, CSS and JavaScript, with no framework, build step or dependencies.

- `index.html` holds the whole page
- `css/style.css` has the light and dark themes
- `js/app.js` runs the temperature system, hero diffusion, sampler, project demos, certificate viewer and chat
- `js/network.js` draws the experience and skills network, re-routing its wires from live element positions every frame
- Type is Instrument Serif, Inter Tight and JetBrains Mono

The canvas demos share one animation loop and pause when they scroll out of view. Motion is reduced when `prefers-reduced-motion` is set.

## Contact

The chat at the bottom of the [site](https://rohithsing.github.io/Portfolio/#talk) drafts the first message for you.

<div align="center">

<sub>Trained on real, messy data. Fine-tuned with chai</sub>

</div>
