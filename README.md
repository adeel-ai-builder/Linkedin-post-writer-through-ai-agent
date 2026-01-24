# 🔗 LinkedIn Post Writer Through AI Agent

This repository contains a LinkedIn Post Writer AI Agent built using a skill-based architecture with Cloud Code Router (CCR).
The project demonstrates how to create an AI-powered system that generates professional and engaging LinkedIn posts from a simple topic input—without requiring advanced AI or machine learning knowledge.

## 📌 Project Overview

The LinkedIn Post Writer works by defining an AI skill that:

Accepts a topic as input

Generates a complete LinkedIn post with:

A strong opening hook

Relevant professional content

3–5 topic-related hashtags

A clear call-to-action

The skill is implemented using a Markdown-based definition, making it easy to understand, extend, and reuse.

## ⚙️ System Requirements
Windows laptop

Windows Subsystem for Linux (WSL)

Ubuntu Linux distribution inside WSL

## 🛠️ Tools & Technologies
Cloud Code Router (CCR) – AI skill execution

Gemini API Key – AI content generation

Python 3 – basic usage (pre-installed in WSL

Markdown (.md) – skill definition

## 🧠 Prerequisites

This project is beginner-friendly. You only need:
Understanding of what a skill is (input → output)

Basic Linux commands (folders & files)

Very basic Python knowledge (functions, strings

🚫 No advanced AI or machine learning background required.

## 🧩 What is a Skill?

A skill defines:

What the AI can do

What input it takes

What output it produces

In this project:

The skill is defined using a Markdown file

Python logic is optional and not required

## 📁 Project Structure
linkedin_post_writer/
│

├── linkedin_post_writer.md   # AI skill definition

└── README.md                 # Project documentation

## ✨ Skill Definition Summary

Skill Name: LinkedIn Post Writer

Input:

topic (string) — Topic of the LinkedIn post

Output:

A professional LinkedIn post containing:

Engaging opening

Topic-relevant content

3–5 hashtags

Call-to-action

## Rules:

Professional tone by default

Content suitable for LinkedIn audience

Hashtags must be relevant

## 🚀 Setup & Usage
1️⃣ Open WSL
wsl

2️⃣ Create Project Folder

mkdir linkedin_post_writer

cd linkedin_post_writer

3️⃣ Create Skill File

nano linkedin_post_writer.md


Paste the skill definition into the file, then save and exit:

CTRL + O → Enter

CTRL + X

4️⃣ Start Cloud Code Router
ccr code

5️⃣ Run the Skill

Provide a topic when prompted, for example:

Run linkedin_post_writer with topic:
"Importance of continuous learning in tech"


The AI agent will generate a complete LinkedIn post instantly
