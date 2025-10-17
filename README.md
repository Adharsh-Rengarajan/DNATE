# DNATE MSL Practice Gym

## Overview

The **DNATE MSL Practice Gym** is a full-stack communication training platform designed for Medical Science Liaisons (MSLs) to practice and refine high-stakes physician interactions. It allows users to simulate real-world conversations, record responses, self-assess performance, and track progress over time.

This project was developed for the **Northeastern University DNATE Hackathon (October 2025)**. It integrates a modern React frontend with a secure Node.js backend and PostgreSQL database, following the DNATE design and data structure guidelines.

---

## Core Features

### 1. Question Practice Interface
- Displays a curated bank of 20 physician questions organized by category and difficulty.
- Supports filtering by **Category**, **Difficulty**, and **Search query**.
- Enables selection of a question and physician persona to start a practice session.

### 2. Persona Profiles
- Includes detailed physician personas: **Oncologist**, **Cardiologist**, and **Neurologist**.
- Each persona contains background, motivations, communication style, and engagement strategies.
- Integrated with backend API for persona-specific questions.

### 3. AI Review
- Supports AI Review
- Export chats

### 4. Self-Assessment
- After recording, users can rate **confidence** and **response quality** on a 1–5 scale.
- Option to add personal notes and reflections.
- Sessions are saved to user history for later analysis.

### 5. Progress Dashboard
- Displays total sessions completed, total practice time, and average confidence score.
- Provides high-level metrics for user performance.
- Connects directly with `user_progress` in the database for live data aggregation.

### 6. Sample Responses
- Shows example expert responses for each question.
- Includes key talking points and structured frameworks.
- Helps users compare their answers with model guidance.




