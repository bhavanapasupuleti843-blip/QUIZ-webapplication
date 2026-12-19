# QUIZ-webapplication
quizapplication
import streamlit as st

st.title("Quiz Web Application")
st.write("Welcome to Python Quiz!")

questions = [
    {
        "question": "Which language is used for AI?",
        "options": ["Python", "HTML", "CSS", "SQL"],
        "answer": "Python"
    },
    {
        "question": "Which language is used for databases?",
        "options": ["Java", "SQL", "CSS", "HTML"],
        "answer": "SQL"
    },
    {
        "question": "What does IoT stand for?",
        "options": [
            "Internet of Things",
            "Input of Technology",
            "Internet of Tools",
            "Integration of Things"
        ],
        "answer": "Internet of Things"
    }
]

score = 0

for i, q in enumerate(questions):
    st.subheader(f"Question {i+1}")
    st.write(q["question"])

    selected = st.radio(
        "Choose your answer:",
        q["options"],
        key=i
    )

    if selected == q["answer"]:
        score += 1

if st.button("Submit Quiz"):
    st.success(f"Your Score: {score}/{len(questions)}")
