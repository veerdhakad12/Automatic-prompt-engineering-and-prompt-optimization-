# Automatic-prompt-engineering-and-prompt-optimization-
Automatic prompt engineering and prompt optimization using ai and generative ai 
# prompt engine.py


import re

TASK_KEYWORDS = {
    "Programming": [
        "code", "program", "python", "java",
        "javascript", "calculator", "function",
        "debug", "software"
    ],
    "Educational": [
        "explain", "define", "describe",
        "teach", "lesson", "concept", "learn"
    ],
    "Writing": [
        "write", "story", "essay",
        "email", "article", "blog", "draft"
    ],
    "Analysis": [
        "analyze", "analysis", "compare",
        "evaluate", "research", "summarize"
    ]
}

ROLE_MAP = {
    "Programming": "Experienced Software Developer",
    "Educational": "Experienced Teacher",
    "Writing": "Professional Content Writer",
    "Analysis": "Analytical Research Assistant",
    "General": "Knowledgeable AI Assistant"
}


def clean_prompt(prompt):
    """Remove extra spaces from the prompt."""
    return re.sub(r"\s+", " ", prompt).strip()


def detect_task(prompt):
    """Detect the type of task using keywords."""
    text = clean_prompt(prompt).lower()

    for task, keywords in TASK_KEYWORDS.items():
        if any(word in text for word in keywords):
            return task

    return "General"


def optimize_prompt(
    prompt,
    audience="Student",
    tone="Simple",
    output_format="Step-by-step explanation",
    context="",
    constraints=""
):
    """Generate a structured optimised prompt."""

    prompt = clean_prompt(prompt)

    if not prompt:
        raise ValueError("Please enter a prompt.")

    task = detect_task(prompt)
    role = ROLE_MAP[task]

    optimized_prompt = f"""
ROLE:
Act as an {role}.

TASK:
{prompt}

CONTEXT:
{context.strip() if context.strip() else "Provide relevant background information."}

TARGET AUDIENCE:
{audience}

TONE:
Use a {tone.lower()} tone.

INSTRUCTIONS:
1. Understand the user's requirements.
2. Provide accurate and relevant information.
3. Explain important concepts clearly.
4. Organize the response logically.
5. Avoid unnecessary repetition.
6. Mention uncertainty when information is insufficient.

OUTPUT FORMAT:
{output_format}

ADDITIONAL CONSTRAINTS:
{constraints.strip() if constraints.strip() else "Keep the response clear and relevant."}
"""

    return optimized_prompt.strip()


def evaluate_prompt(prompt):
    """Evaluate structural completeness of the prompt."""

    text = prompt.lower()

    checks = {
        "Clear Task": "task:" in text,
        "Role Defined": "role:" in text,
        "Context Section": "context:" in text,
        "Audience Defined": "target audience:" in text,
        "Instructions Included": "instructions:" in text,
        "Output Format": "output format:" in text,
        "Constraints": "additional constraints:" in text
    }

    score = round(
        sum(checks.values()) / len(checks) * 100
    )

    return score, checks
    # app.py
    
import streamlit as st

from prompt_engine import (
    optimize_prompt,
    evaluate_prompt
)

st.set_page_config(
    page_title="Prompt Optimization Engine",
    page_icon="✨",
    layout="wide"
)

st.title(
    "Automated Prompt Engineering "
    "and Prompt Optimisation Engine"
)

st.write(
    "Convert a basic prompt into a structured "
    "and optimised prompt."
)

with st.form("prompt_form"):

    user_prompt = st.text_area(
        "Enter your original prompt",
        placeholder="Example: Explain Machine Learning"
    )

    col1, col2 = st.columns(2)

    with col1:

        audience = st.selectbox(
            "Target Audience",
            [
                "School Student",
                "College Student",
                "Beginner",
                "Professional",
                "General Audience"
            ]
        )

        tone = st.selectbox(
            "Select Tone",
            [
                "Simple",
                "Professional",
                "Friendly",
                "Formal",
                "Detailed"
            ]
        )

        context = st.text_area(
            "Context (Optional)"
        )

    with col2:

        output_format = st.selectbox(
            "Output Format",
            [
                "Bullet Points",
                "Step-by-step explanation",
                "Table",
                "Short Paragraph",
                "Detailed Report"
            ]
        )

        constraints = st.text_area(
            "Additional Constraints (Optional)"
        )

    submitted = st.form_submit_button(
        "Optimise Prompt"
    )


if submitted:

    if not user_prompt.strip():

        st.error("Please enter a prompt first.")

    else:

        try:

            optimized = optimize_prompt(
                user_prompt,
                audience,
                tone,
                output_format,
                context,
                constraints
            )

            score, checks = evaluate_prompt(
                optimized
            )

            st.subheader("Optimised Prompt")

            st.code(
                optimized,
                language="text"
            )

            st.metric(
                "Structural Completeness Score",
                f"{score}%"
            )

            st.caption(
                "This score measures the presence of "
                "seven prompt sections, not actual AI "
                "answer quality."
            )

            st.subheader("Evaluation Checklist")

            for section, passed in checks.items():

                if passed:
                    st.write("✅", section)
                else:
                    st.write("❌", section)

            st.download_button(
                label="Download Optimised Prompt",
                data=optimized,
                file_name="optimized_prompt.txt",
                mime="text/plain"
            )

        except ValueError as error:

            st.error(str(error))


st.divider()

st.caption(
    "Developed using Python, Regex and Streamlit."
    
)
# main.py

from prompt_engine import (
    optimize_prompt,
    evaluate_prompt
)


def main():

    original = input("Enter your prompt: ")

    audience = input(
        "Target audience [College Student]: "
    ).strip() or "College Student"

    tone = input(
        "Tone [Simple]: "
    ).strip() or "Simple"

    output_format = input(
        "Output format [Bullet Points]: "
    ).strip() or "Bullet Points"

    context = input("Context (optional): ")

    constraints = input(
        "Constraints (optional): "
    )

    optimized = optimize_prompt(
        original,
        audience,
        tone,
        output_format,
        context,
        constraints
    )

    score, checks = evaluate_prompt(optimized)

    print("\n--- OPTIMISED PROMPT ---\n")

    print(optimized)

    print("\nStructural Completeness Score:", score, "%")

    print("\nEvaluation Checklist:")

    for name, passed in checks.items():

        print(
            "PASS" if passed else "FAIL",
            "-",
            name
        )

    with open(
        "optimized_prompt.txt",
        "w",
        encoding="utf-8"
    ) as file:

        file.write(optimized)

    print("\nSaved as optimized_prompt.txt")


if __name__ == "__main__":
    main()
# requirement.txt

streamlit>=1.30
pandas>=2.0
matplotlib>=3.7
jupyterlab>=4.0

# Automated Prompt Engineering and Prompt Optimisation Engine

## Introduction

This project is designed to convert simple user prompts into structured and optimised prompts.

It uses Python, Regular Expressions, keyword-based task detection and rule-based optimisation.

## Features

- Prompt cleaning
- Task detection
- Automatic role assignment
- Context addition
- Audience selection
- Tone selection
- Output format selection
- Prompt quality checklist
- Structural score calculation
- Download optimised prompt
- Streamlit web interface

## Technologies Used

- Python
- Streamlit
- Pandas
- Matplotlib
- Regular Expressions
- JupyterLab

## Installation

Install dependencies:

pip install -r requirements.txt

## Run Project

streamlit run app.py

## Project Workflow

1. User enters a basic prompt.
2. System cleans the prompt.
3. System detects the task category.
4. System assigns a suitable role.
5. System adds context and instructions.
6. System creates an optimised prompt.
7. System calculates structural completeness.
8. User downloads the result.

## Limitations

- Keyword-based task detection can make mistakes.
- Evaluation checks prompt structure, not actual AI response quality.
- Current version does not use a trained AI model or external LLM API.

## Future Scope

- LLM API integration
- Multilingual prompt optimisation
- Prompt history
- Advanced semantic evaluation
- Database integration


#.gitignore

__pycache__/
*.pyc
.venv/
venv/
.env
.ipynb_checkpoints/
.DS_Store




    
