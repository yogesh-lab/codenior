# 🕵️‍♂️ CodeCase (formerly LeetNoir)
**"Where Algorithmic Efficiency Closes Cases."**

[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Monaco Editor](https://img.shields.io/badge/Monaco-Editor-blue?style=for-the-badge)](https://microsoft.github.io/monaco-editor/)

---

## 📄 1. Project Overview & Philosophy

**CodeCase** is an immersive, narrative-driven gamification platform built on top of classic Data Structures and Algorithms (DSA) problems. 

### The Problem
Most self-taught developers and students abandon DSA preparation because LeetCode, HackerRank, and standard curricula lack immediate dopamine loops. They feel like abstract math quizzes rather than problem-solving adventures.

### The Solution
CodeCase reframes algorithmic problems as criminal investigations. A two-pointer array solution isn't just code—it’s a crime-scene search grid to find two accomplices matching a specific physical weight profile. By transforming abstract data into "evidence," users focus deeper, retain concepts longer, and overcome the cognitive friction of starting difficult problems.

---

## 🛠️ 2. Tech Stack & Architecture

To keep the application highly responsive and easy to deploy, CodeCase relies on a secure, lightweight Client-Side Sandbox engine rather than complex Docker-based backends.

*   **Frontend UI:** Next.js 14/15 (App Router), React, Tailwind CSS
*   **The UI Theme:** "Terminal Noir" — Dark mode, neon green/amber typography, low-contrast shadows, retro terminal components.
*   **Code Editor Component:** `@monaco-editor/react` (The open-source core powering VS Code).
*   **Database:** Static client-side `cases.json` configuration file for rapid iteration.
*   **Code Execution Engine:** Client-side JavaScript Function Evaluation via dynamic execution wrappers (designed to eventually run in Web Workers).

---

## 🚀 3. Getting Started

### Prerequisites
* Node.js (v18.x or later)
* npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/codecase.git
   cd codecase
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Investigate:** Open [http://localhost:3000](http://localhost:3000) in your browser to view the detective dashboard.

---

## 🗂️ 4. Directory Structure

```text
codecase/
├── src/
│   ├── app/
│   │   ├── layout.tsx         # Global Theme & Cyberpunk Providers
│   │   ├── page.tsx           # Case Selection / Case Map View
│   │   └── case/[id]/
│   │       └── page.tsx       # Dynamic Workspace (Split Pane Editor)
│   ├── components/
│   │   ├── CaseFile.tsx       # Left Pane: Noir Narrative & Evidence List
│   │   ├── CodeTerminal.tsx   # Right Pane: Monaco Editor instance
│   │   └── EvidenceOutput.tsx # Bottom Pane: Test case results & Forensics
│   ├── data/
│   │   └── cases.json         # Complete mapping of stories, inputs, and test cases
│   └── utils/
│       └── evaluator.ts       # Secure Client-side JS runner
├── package.json
└── tailwind.config.js
```

---

## 📁 5. Adding New Cases (The Data Model)

Want to add a new LeetCode problem? Simply append a new object to `src/data/cases.json`. The platform dynamically reads this file to build the UI and test suites.

```json
{
  "id": "valid-palindrome",
  "title": "Case #301: The Mirror Cipher",
  "difficulty": "Easy",
  "leetcodeEquivalent": "Valid Palindrome (LeetCode 125)",
  "narrative": {
    "briefing": "A serial thief leaves taunting notes. Strip away the punctuation and spaces to reveal if the underlying message reads the same forwards and backwards.",
    "evidenceLocker": "A single string containing the unformatted taunt (`message`)."
  },
  "boilerplate": "function solveCase(message) {\n    // Decode the pattern here\n    return false;\n}",
  "testCases": [
    {
      "input": ["A man, a plan, a canal: Panama"],
      "expected": true,
      "clueUnlocked": "Forensics confirms the exact alphanumeric symmetry."
    }
  ]
}
```

---

## ⚙️ 6. The Execution Engine

User code is executed purely in the browser. The core engine (`evaluator.ts`) takes the editor string, binds it to memory using `new Function()`, and maps it against the hidden inputs in the `cases.json` file. 

*Note: In the next iteration, this will be moved to a Web Worker to implement a strict $O(N^2)$ execution timeout and prevent browser freezing during infinite loops.*

---

## 🔮 7. Future Roadmap (Post-MVP)

- [ ] **Web Worker Isolation:** Prevent infinite loops from crashing the main UI thread.
- [ ] **The Clock Is Ticking:** Introduce a Time Complexity Timer. If the algorithm is too slow ($O(N^2)$ instead of $O(N)$), the narrative triggers: "The suspect fled! Your footprint analysis took too long."
- [ ] **The AI Captain:** Integrate an LLM webhook acting as the "Police Captain". If a user fails a test case 3 times, they receive a text hint written in grizzled, hardboiled detective dialogue.
- [ ] **Persistent Storage:** Move `cases.json` to Supabase to save user progress, Detective XP, and closed case badges.

---

## 🤝 8. Contributing

Are you a detective looking to join the precinct? 
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

*CodeCase — Solving the crime, one algorithm at a time.*