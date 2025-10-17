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

```mermaid
classDiagram
    %% ================= FRONTEND =================
    class MSLFrontend {
      +Select Persona & Question
      +Record Audio/Video Response
      +Submit Confidence & Quality Ratings
      +Add Personal Notes
      +View Practice History
      +View Progress Dashboard
      +Fetch Sample Expert Responses
    }

    %% ================= BACKEND =================
    class NodeBackend {
      +Authenticate MSL via JWT
      +Serve Questions & Personas
      +Store Practice Sessions
      +Compute Progress Metrics
      +Generate Signed Recording URLs
      +Restrict Access by user_id
    }

    %% ================= CONTROLLERS =================
    class AuthController {
      +login()
      +register()
      +refresh()
    }

    class QuestionsController {
      +listQuestions(category, difficulty, persona)
      +getQuestion(questionId)
    }

    class PersonasController {
      +listPersonas()
      +getPersona(personaId)
      +getPersonaQuestions(personaId)
    }

    class SessionsController {
      +createSession(userId, questionId, personaId)
      +updateSession(confidence, quality, notes)
      +getSessionHistory(userId)
    }

    class ProgressController {
      +getProgress(userId)
      +getDashboard(userId)
    }

    class ResponsesController {
      +listSampleResponses(questionId)
    }

    %% ================= DATABASE =================
    class PostgreSQL {
      <<Database>>
      +users
      +personas
      +questions
      +practice_sessions
      +user_progress
      +sample_responses
    }

    %% ================= RELATIONSHIPS =================
    MSLFrontend --> NodeBackend : REST API Calls (JSON)
    NodeBackend --> AuthController
    NodeBackend --> QuestionsController
    NodeBackend --> PersonasController
    NodeBackend --> SessionsController
    NodeBackend --> ProgressController
    NodeBackend --> ResponsesController

    AuthController --> PostgreSQL : users
    QuestionsController --> PostgreSQL : questions
    PersonasController --> PostgreSQL : personas
    SessionsController --> PostgreSQL : practice_sessions
    ProgressController --> PostgreSQL : user_progress
    ResponsesController --> PostgreSQL : sample_responses


