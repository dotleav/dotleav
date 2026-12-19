# Hi there, I am Aka

I am a medical student, not a software engineer. I do not even consider myself a vibe coder. I just explain my problems to AI in plain English (and broken English), paste the result into VS Code, run a few PowerShell commands, and stare at the screen hoping nothing explodes.

I have zero formal IT background and no plans to turn any of this into a business. I do not sell AI-assisted apps or pretend the code is a solo masterpiece. Everything on this account exists to help me survive medical school without drowning in static PDFs and Word documents.

---

### How This Usually Goes

1. I get annoyed by a tedious study task.
2. I ask an AI to build a web app for it.
3. Something breaks immediately.
4. I copy the error message, paste it back, and pretend I am debugging.
5. Something resembling a working tool comes out the other side.
6. After 400 commits of doing this, I finally learned `git init`, `git add .`, `git commit -m "Claude did stuff"`, and `git push` like they were Harry Potter spells (still had no idea what merge or pull requests were).
7. I did not even know VS Code had a preview feature, so the first 300 commits were mostly just spam-commits to check if anything worked.
8. Oh, and I do not even have Claude Code. Everything was made with regular web Claude (free plan) and Gemini (I have a plus account at least), constantly asking for a `.patch` file so I could run `git apply` (less often now after installing desktop Gemini).

---

### Things I Somehow Got Working

- **Soalin**: A web-based quiz and practice platform built because scrolling through static `.pdf` and `.docx` materials and question banks was draining my will to live. Yes, I tried RAG tools like NotebookLM, but they did not support image-based questions when I needed them (they do now, though they are still confusing to use), and I still need rote repetition for certain questions. Soalin converts `.docx` and `.pdf` files using specific templates into interactive quizzes, flashcards, CBT simulations, and multiplayer drills, complete with a built-in PDF reader, an Android APK wrapper, and an unnecessary collection of Persona 5 UI styling, Spy x Family banners, 90 capybara images, 123 cat images, and Indonesian political meme sound effects for right and wrong answers.
- **Compos-Mentis**: A personal study app and clinical patient-roleplay simulator for practicing history-taking, physical exams, and differential diagnosis across 10+ medical specialties (with actual ECG, X-ray, and dermatology images), named after the exact mental state I try to maintain right before OSCEs. It runs on a TypeScript/React frontend and a multi-provider API backend, which is a fancy way of saying it is powered by free-tier APIs and optimism (I did buy some tokens, though I doubt that will be a regular thing).
- **aka-ai**: A custom Claude plugin bundling the personal AI skills and Python scripts I use to avoid repeating the same instructions over and over. It includes **soalin** (for building, auditing, and mapping PDF sources into `.docx` question banks), **transkrip** (for turning raw lecture transcripts into cleaned-up literal markdown with ASR fixes), **tabel-cr** (for generating clinical reasoning tables consisting cases backed by bundled references), **tutor**, **softfiler**, and **aka-help-me** (all three for personal uses I'd rather not explain because it's complicated).

*Strictly for personal study and self-use. Please do not look at the source code too closely, and definitely do not ask me to explain how a specific function works. And yes, all the technical terminology in this README was also reworked by AI.*

---

### Tools I Mostly Pretend to Understand

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)

---

### Evidence of Pushing to Main (My beautiful spam-commits)

![dotleav's GitHub stats](https://github-readme-stats.vercel.app/api?username=dotleav&show_icons=true&theme=default&hide_border=true)
