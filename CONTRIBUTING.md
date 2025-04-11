# 🤝 Contributing to ExamVault
Welcome to **ExamVault** — a community-driven platform for organizing and practicing past paper questions for O/A Level and IGCSE exams. Whether you're a student, educator, or developer, your help makes this project better for everyone.

---

## 🚀 Setup Instructions

To get started with contributing to ExamVault, follow these steps:

### 1. Fork the Repository

Click the **Fork** button at the top right of [this repo](https://github.com/fam007e/examvault) to create your own copy.

### 2. Clone Your Fork

```bash
git clone https://github.com/yourusername/examvault.git
cd examvault
```

### 3. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 4. Make Changes

Make edits to questions, improve the structure, or work on the web interface.

### 5. Commit and Push

```bash
git add .
git commit -m "Add: your message here"
git push origin feature/your-feature-name
```

### 6. Submit a Pull Request

Go to your forked repo and open a Pull Request (PR) to the `main` branch of this repository.

---

## 🧾 Guidelines for Contributions

We’re building a **community-powered question bank** for O/A/IGCSE level exams — and we’d love your help! Whether you’re contributing new questions, enhancing the codebase, or improving the UI/UX, here’s how to do it right.

### 📘 For Question Submissions

🗂️ **Directory Structure (Standardized for Server Use):**
```
question-bank/
└── CAIE/
    ├── O-Level/
    │   └── 4024-Mathematics/
    │       └── Paper-1/
    │           ├── images/
    │           │   └── 4024_w24_qp_11_Fig_1_2.png
    │           ├── 4024_w24_qp_11.md
    │           └── 4024_w24_qp_12.md
```

📝 **Markdown File Format**  
Questions are written in Markdown with YAML front matter for metadata to allow parsing on the server:

```md
---
course_code: 4024
exam_board: CAIE
level: O-Level
paper: Paper-1
variant: 11
session: w24
topic: Algebra
question_number: 1
---

### Question 1

A number is multiplied by 3 and then 5 is added to the result. The final answer is 20.  
What is the number?

**A.** 3  
**B.** 4  
**C.** 5  
**D.** 6

**Answer:** C  
**Explanation:** Let the number be x. Then, 3x + 5 = 20 → x = 5
```

📌 **Image Naming Convention**:  
Images used in questions must follow this format:

```text
<subjectcode>_<session>_<type>_<paper>_Fig_<figure#>.png
```
Example: `4024_w24_qp_11_Fig_1_2.png`

✅ **Make sure**:
- Images are placed in the `images/` directory of the respective paper.
- Only use relative paths to reference images (`![](images/filename.png)`).
- Avoid non-standard Markdown extensions unless supported by the parser (e.g., MathJax).

### 💻 Code Contributions (Frontend/Backend)

If you're contributing to the **site's infrastructure or functionality**:

- 🔧 **Backend**:
  - Follow the framework's project structure (e.g. Django apps or Express.js routing).
  - Keep question parsing logic in its own module.
  - Validate YAML front matter and Markdown syntax.
  - Add database migration scripts if needed.

- 🎨 **Frontend**:
  - Use dynamic rendering for `.md` content (e.g., via `react-markdown`).
  - Support LaTeX via KaTeX/MathJax if necessary.
  - Build UI components for topic-wise tests and filtering.

- 🧪 **Testing**:
  - Write unit tests for new utilities or rendering logic.
  - Test question fetch routes locally before pushing.

### 🧪 For Mock Tests

Structure:

```
mock-tests/
└── olevel/
    └── math/
        ├── algebra-mock-01.md
        └── geometry-mock-01.md
```

Each file should include:
- Questions (same format as above)
- Metadata (YAML front matter)
- Topic labels
- (Optional) Answers & explanations

### 🌐 Translations

Place localized content in a `/translated` subfolder:
```
question-bank/
└── CAIE/
    └── O-Level/
        └── 4024-Mathematics/
            └── translated/
                └── 4024_w24_qp_11_bn.md
```

Use standard language codes (`_bn`, `_fr`, `_es`).

### 🛡️ Contribution Tips

- Keep PRs focused and clean.
- Use clear commit messages: `Add 2024 Paper 1 Algebra questions for 4024`.
- Make sure your Markdown renders correctly locally.
- Run a linter/formatter if code is included.
- If you’re adding a new feature, document it in the `README.md` or open a discussion.

🎉 **We appreciate all contributions!**  
Use Issues to suggest improvements or discuss major changes.