# LectureLift

AI-powered study guide platform that transforms lecture transcripts into summaries, flashcards, key concepts, semantic study sections, and grounded Q&A.

## Live Demo

🌐 https://lecturelift.org

## Screenshots

### Homepage

![Homepage](LectureLift1.png)

### Study Guide Generation

![Study Guide](LectureLift2.png)

### AI Generated Outline

![Outline](LectureLift3.png)

### Quick Summary

![Quick Summary](LectureLift4.png)

### Flashcards

![Flashcards](LectureLift5.png)

### Learning Coach (Q&A)

![Learning Coach](LectureLift6.png)



## Problem

Students often spend hours rewatching lectures and manually creating notes. Important concepts can be difficult to find, and long transcripts are not optimized for learning.

## Solution

LectureLift converts lecture transcripts into structured learning materials that help students study more efficiently.

Users can:

- Generate study guides
- Create flashcards
- Identify key concepts
- Ask questions about lecture content
- Review AI-generated lecture sections
- Learn from source-grounded answers

## Key Features

- Transcript ingestion from YouTube lectures
- AI-generated summaries
- Flashcard generation
- Semantic lecture sectioning
- Grounded Q&A system
- Transcript fallback handling
- Multi-layer caching
- Student-focused UX

## Tech Stack

### Backend

* Python
* Flask

### Database

* PostgreSQL

### AI

* OpenAI GPT-5 Mini

### Frontend

* HTML
* CSS
* JavaScript

### Infrastructure

* Replit
* GitHub

### Engineering Concepts

* API Integration
* Caching
* Fallback Logic
* Semantic Search
* Prompt Engineering


## Technical Highlights

- Built using Python and Flask
- Implemented transcript retrieval workflows
- Added caching for performance and reliability
- Designed fallback mechanisms for transcript failures
- Improved production reliability through debugging and deployment testing
- Created a grounded retrieval workflow to reduce hallucinations

## Architecture Overview

```text
User
 ↓
Flask Application
 ↓
Transcript Retrieval Layer
 ↓
OpenAI Processing Layer
 ↓
PostgreSQL Cache
 ↓
Study Guide + Q&A Output
```

### System Components

**Transcript Intelligence Agent**

* Retrieves and processes lecture transcripts
* Uses multiple transcript sources with fallback handling

**Study Guide Agent**

* Generates summaries, key concepts, flashcards, and study guides using OpenAI

**Learning Coach Agent**

* Powers grounded Q&A using transcript retrieval and AI synthesis

### Reliability Features

* Two-layer caching architecture (memory + PostgreSQL)
* Transcript retrieval fallback workflow
* AI response quality checks
* Graceful degradation when services fail


## What I Learned

This project strengthened my understanding of:

- AI-powered applications
- API integrations
- Prompt engineering
- Debugging production systems
- Application deployment
- Product design and user experience

## Future Improvements

- User accounts
- Saved study sessions
- PDF export
- Quiz generation
- Enhanced analytics
