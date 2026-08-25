# AI_Persona_PEGAI Assignment
# AI Career Counsellor

An AI-powered web application that provides career guidance from multiple specialized AI career counsellor personas using the **Google Gemini API**.

The application allows a user to ask a career-related question to one counsellor or select multiple counsellors and receive separate responses from each professional perspective.

---

## Project Overview

Choosing the right career path can require advice from different perspectives. A technical expert may focus on programming and projects, while an HR professional may focus on employability and interviews.

This project addresses this problem by providing multiple AI career counsellor personas in a single web application.

The user can:

- Select one career counsellor persona.
- Select multiple career counsellor personas.
- Enter a career-related question.
- Receive a response based on the selected persona's professional perspective.
- Compare advice from multiple counsellors.
- Copy generated advice.
- View previous questions and responses through the chat history.

All AI responses are generated using the **Google Gemini API**.

---

## Objectives

The main objectives of the project are:

1. Develop a web-based AI Career Counsellor.
2. Integrate the Google Gemini API.
3. Implement multiple AI career counsellor personas.
4. Use persona-specific prompt engineering.
5. Allow users to select one or multiple personas.
6. Generate meaningfully different responses for different personas.
7. Use a single Gemini API request when multiple personas are selected.
8. Provide a simple and user-friendly interface.
9. Handle basic input and API errors.
10. Keep the entire application inside one HTML file.

---

## Application Theme

### AI Career Counsellor

The application is designed specifically for career guidance.

It provides different professional perspectives on career-related questions.

The main personas are:

### 1. Technical Career Counsellor

Focuses on:

- AI/ML
- Programming
- Software development
- Technical skills
- Projects
- Technical interview preparation

### 2. HR & Placement Counsellor

Focuses on:

- Resume preparation
- Interviews
- Employability
- Recruitment
- Communication
- Placement preparation

### 3. Academic & Research Counsellor

Focuses on:

- Higher studies
- MS/M.Tech
- PhD
- Research
- Academic development
- Certifications

### 4. Entrepreneurship Counsellor

Focuses on:

- Startups
- Business ideas
- Freelancing
- Product development
- Entrepreneurship
- Innovation

Additional personas can also be included, such as:

- Career Planning Counsellor
- Industry & Skills Counsellor

Each persona has a clearly different professional focus.

---

## User Interaction

### Ask One Persona

The user can select exactly one persona and enter a question.

For example:

> I know Python and basic Machine Learning. What should I learn to become an AI Engineer?

The selected counsellor provides advice according to its defined professional perspective.

For example:

**Technical Career Counsellor** may focus on:

- Advanced Python
- Machine Learning algorithms
- Deep Learning
- Data structures
- AI projects
- Technical portfolio development

The response is generated specifically from the selected persona's perspective.

---

### Ask Multiple Personas

The user can select multiple personas using checkboxes.

Example:

```text
Select Career Counsellor Persona(s):

☐ Technical Career Counsellor
☐ HR & Placement Counsellor
☐ Academic & Research Counsellor
☐ Entrepreneurship Counsellor
