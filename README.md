# 🚀 PromptLab – Multi-Model AI Prompt Engineering Platform

**PromptLab** is an advanced AI-powered prompt engineering and evaluation platform built using Python and Gradio. It integrates multiple AI providers, allowing users to experiment with prompts and evaluate their quality through a single interface.

## 🎯 Project Overview

Writing effective prompts is essential for getting better results from AI models. PromptLab aims to simplify this process by providing a platform to test prompts, generate AI responses, and evaluate prompt quality.

## ✨ Key Features

- **Multi-Model Integration:** Connect with Groq, Google Gemini, and OpenAI.
- **Prompt Testing:** Enter and experiment with different prompts.
- **AI Response Generation:** Generate responses using supported AI models.
- **Prompt Evaluation:** Evaluate prompts using structured quality criteria.
- **Evaluation Reports:** View prompt evaluation scores and feedback.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Gradio | Web interface |
| Groq API | AI model integration |
| Google Gemini API | AI model integration |
| OpenAI API | AI model integration |
| Pydantic | Structured data validation |

## 🏗️ Project Structure

```text
PromptLab/
│
├── docs/
│   ├── architecture.md
│   └── project-overview.md
│
├── screenshots/
│   └── README.md
│
├── PromptLab (1).ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/kurvashashanth/PromptLab.git
cd PromptLab
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Configure your API keys using environment variables or the platform's secrets manager.

4. Run the application using the appropriate entry point once the application source code is available.

## 🔐 API Key Security

- API keys are not stored in the source code.
- Use environment variables or platform secrets.
- Refer to `.env.example` for the required variable names.
- Never upload real API keys to GitHub.

## 📊 Evaluation Example

Example prompt evaluation result:

**Overall Score: 94/100 – Excellent**

| Evaluation Criteria | Score |
|---|---:|
| Clarity | 20 |
| Specificity | 20 |
| Context | 16 |
| Structure | 18 |
| Completeness | 20 |
| **Total** | **94/100** |

*Example result from project testing.*

## 👨‍💻 Developer

**Kurva Shashanth Kumar**

- GitHub: [kurvashashanth](https://github.com/kurvashashanth)
- LinkedIn: [Kurva Shashanth Kumar](https://www.linkedin.com/in/kurva-shashanth-kumar-7155973b0/)
