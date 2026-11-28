# 🚗 Automotive Knowledge Hub

A free, modern learning hub for **students and young engineers**. Explore how a car is designed, built, checked for quality and made safe for workers, using real, hands-on simulators that run in your browser.

🌐 **Live site:** [https://rashidia.github.io/Automotive-Knowledge-Hub/](https://rashidia.github.io/Automotive-Knowledge-Hub/)

---

## 🎯 Purpose

Connect mathematics, engineering principles and real automotive practice in one place. Instead of only reading about welding, robots, statistics or ergonomics, learners can open a simulator, change the settings and see what happens.

---

## ✨ What is on the hub

| Section | What it does |
|---|---|
| **Journey of a car** | Four stages (Design, Build, Quality, People and safety). Click a stage to filter the simulators that belong to it. |
| **Simulators** | Eight cards with a short description, what you will learn, tags, a **Launch** button for the live app and a link to the source code. Search and stage filters included. |
| **Key terms** | 12 flip cards explaining terms such as body-in-white, Ackermann steering, weld lobe, Cpk, poka-yoke, REBA and Lifting Index. |
| **Quick quiz** | Five questions based on the simulators, with instant feedback and a saved best score. |
| **Three languages** | Switch between **English, Bahasa Malaysia and Mandarin (中文, Simplified Chinese)** with the EN / BM / 中文 button. Everything is translated: menus, simulator cards, key terms and the quiz. Search also works in all three languages. Your choice is saved in the browser, and the first visit follows your device language. |
| **Extras** | Dark and light themes, keyboard shortcuts, animated background, mobile-friendly layout. |

**Keyboard shortcuts:** `/` search · `T` switch theme · `L` cycle language (EN → BM → 中文) · `Esc` clear search

---

## 🛠️ Simulators linked from the hub

| Simulator | Stage | Focus | Live app | Source |
|---|---|---|---|---|
| **Automotive Simulations (student version)** | Design | Dashboard with Car Anatomy Lab (3D car, six systems, guided tour in English and Malay), spot welding, welding maths, car plant process, laser seam tracking, ADAS simulator (levels 0 to 5) and torque monitoring | [Open](https://rashidia.github.io/Automotive-simulation-student-version/) | [GitHub](https://github.com/RashidiA/Automotive-simulation-student-version) |
| **AR Gesture CAD Studio** | Design | Gesture-controlled 3D CAD with webcam hand tracking, STL import, extrusion and Boolean operations | [Open](https://ar-gesture-cad-studio-yovhcowlmh6mesydbs7wtj.streamlit.app/) | [GitHub](https://github.com/RashidiA/AR-Gesture-CAD-Studio) |
| **Industrial Robot Cloud Simulator** | Build | Offline robot programming for spot welding and material handling, inverse kinematics, gesture teach pendant | [Open](https://industrial-robot-cloud-simulator-54jggbftztagnuxosqtvzr.streamlit.app/) | [GitHub](https://github.com/RashidiA/Industrial-Robot-Cloud-Simulator) |
| **Spot Weld Process Simulator** | Build | Weld lobe mapping for multi-layer sheet steel, nugget growth and expulsion limits | [Open](https://spot-weld-process-simulator-jogq55brt4wsqfy8sgonbp.streamlit.app/) | [GitHub](https://github.com/RashidiA/Spot-Weld-Process-Simulator) |
| **Process Capability Study** | Quality | Cp, Cpk, PPM, control chart, histogram and PDF audit report | [Open](https://process-capability-study-apjprzx7rkxtwwerctdqz3.streamlit.app/) | [GitHub](https://github.com/RashidiA/Process-Capability-Study) |
| **Ergonomic Risk Evaluation (REBA)** | People and safety | Webcam posture scoring with REBA, NIOSH lifting analysis and PDF report | [Open](https://ergonomic-risk-evaluation-reba-xugjcmzcuciyhtkz3adgbk.streamlit.app/) | [GitHub](https://github.com/RashidiA/Ergonomic-Risk-Evaluation-REBA) |
| **Smartphone ADAS Pro** | People and safety | Phone-camera driver-assistance demo: detects vehicles, pedestrians, animals, road signs and traffic lights, shows the lane in blue and warns on lane drift | [Open](https://smartphone-adaspro-app-2uumyn58jvniwsku8uspgu.streamlit.app/) | [GitHub](https://github.com/RashidiA/Smartphone-ADASPro-App) |
| **ADAS Pro + Navigation** 🆕 | People and safety | Standalone phone version of ADAS Pro with GPS speed, map speed limit, destination search, turn-by-turn voice (English or Bahasa Melayu), mini-map, lane hints and a mirrored windscreen HUD | [Open](https://rashidia.github.io/ADAS-Pro-Nav-App/) | [GitHub](https://github.com/RashidiA/ADAS-Pro-Nav-App) |

> 💡 **Good to know**
> * Free Streamlit apps go to sleep when nobody uses them. If a page says it is waking up, wait about 30 seconds.
> * **ADAS Pro + Navigation** also asks for your location (GPS). Set it up before driving and never use a phone app while the vehicle is moving.
> * Apps marked **Webcam** ask for camera permission and work best on a laptop or desktop in good light. Video is processed for the simulation; check each app's repository for details.

---

## 🚀 Run it locally

The hub is a single static file with no build step and no dependencies.

1. **Clone or download** this repository.
2. Open `index.html` in any modern browser, or serve the folder with a local server (for example VS Code Live Server).

---

## ➕ Add or edit content

Everything is edited at the top of the `<script>` section in `index.html`:

| List | Use it to |
|---|---|
| `SIMS` | Add, remove or reword simulators (title, stage, colour, description, three learning points, tags, live link, repository link, icon). Descriptions and learning points have an English `en` and a Bahasa Malaysia `bm` version; the Mandarin version goes in `ZH_SIMS` (see below). |
| `STAGES` | Rename or add journey stages (`t` = name, `x` = description, each with `en` and `bm`). A simulator's `stage` must match a stage `id`. |
| `TERMS` | Add or edit key-term flip cards (`t` = term, `d` = meaning, each with `en` and `bm`). |
| `QUIZ` | Add questions (`q` question, `o` options, `w` explanation, each with `en` and `bm`; `a` is the index of the correct option starting at 0). |
| `UI` | Edit the page texts, buttons and quiz messages. English (`en`) and Bahasa Malaysia (`bm`) are at the top; Mandarin is `UI.zh`. Tags are translated in `TAGS_BM` and `TAGS_ZH`. |
| `ZH_STAGES`, `ZH_SIMS`, `ZH_TERMS`, `ZH_QUIZ` | The Mandarin text for stages, simulators (matched by `title`), terms and quiz questions (matched by order). When you add a simulator, term or quiz question, add its Mandarin entry here too. |

**Adding another language:** add its code to `LANGS`, a `UI.<code>` block, a tag map, and translations merged in the same way as the `mergeZh` function, then add a button inside `#lang`.

After editing, commit the change. GitHub Pages republishes the site within a minute or two.

---

## 🌍 Publish with GitHub Pages

1. Go to **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then save.
3. The site appears at `https://<your-username>.github.io/<repository-name>/`.

---

## 📂 Project structure

```text
├── index.html   # The whole hub: page, styles, content lists and scripts
└── README.md    # This file
```

---

## ⚠️ Disclaimer

The simulators are simplified for teaching. Their results are **not** for real vehicle design, welding procedure approval, quality certification or workplace safety decisions.

---

## 👤 Author

Created by [RashidiA](https://github.com/RashidiA). Suggestions for new simulators and topics are welcome: open an issue or a pull request.
