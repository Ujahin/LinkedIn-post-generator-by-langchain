# LinkedIn-post-generator-by-langchain

[![Open In Colab](https://colab.research.google.com/drive/1K78YZBMJ-0O9M_ZX2OOz5qijDlnMV8-L?usp=sharing)](COLAB_NOTEBOOK_LINK)
## Project Overview

This project implements an AI-powered LinkedIn Post Generator using **LangChain and Groq LLM**. It generates professional and engaging LinkedIn posts based on user-provided topics and preferred languages.

The system uses a conditional routing mechanism to classify topics into two categories: **Tech** and **General**. Based on the classification, the router hands over the task to the appropriate specialized writer agent.

## Key Features

- Accepts user-provided topics and preferred languages.
- Automatically classifies topics as Tech or General.
- Uses two specialized writer agents for content generation.
- Implements conditional handover based on topic classification.
- Generates professional LinkedIn posts in the selected language.
- Produces posts consisting of 2–4 short paragraphs.
- Ends each post with a thoughtful question or call-to-action.

## Agent Architecture

The system consists of three LLM-powered agents:

### 1. Router Agent

The Router Agent analyzes the user's topic and determines its category.

It classifies topics into:

- **Tech:** Artificial Intelligence, Machine Learning, Data Science, Programming, Cybersecurity, and other technology-related subjects.
- **General:** Leadership, Productivity, Career Development, Communication, Education, and other non-technology subjects.

The router returns either `Tech` or `General` to determine which writer agent receives the task.

### 2. Tech Writer Agent

The Tech Writer Agent specializes in technology-related topics.

It generates informative and engaging LinkedIn posts while maintaining a professional tone and avoiding unnecessary technical jargon.

### 3. General Writer Agent

The General Writer Agent specializes in non-technology topics, including business, leadership, productivity, career development, and personal growth.

It creates meaningful and relatable LinkedIn posts tailored to the user's selected language.

## Workflow and Conditional Routing Logic

The application follows this workflow:

1. **User Input:** The user provides a topic and preferred language.
2. **Topic Classification:** The Router Agent analyzes the topic and classifies it as Tech or General.
3. **Conditional Handover:** Python conditional logic determines which writer agent receives the request.
4. **Content Generation:** The selected writer agent generates the LinkedIn post.
5. **Final Output:** The generated post is returned in the requested language.

### Routing Logic

The system implements conditional handover using Python's `if-else` statement:

```python
if "tech" in category:
    response = tech_writer.invoke({
        "topic": topic,
        "language": language
    })
else:
    response = general_writer.invoke({
        "topic": topic,
        "language": language
    })
```

This ensures that technology-related topics are handled by the Tech Writer Agent, while all other topics are handled by the General Writer Agent.

## System Architecture

```text
             User Input
           (Topic + Language)
                   |
                   v
              Router Agent
                   |
          Topic Classification
                   |
             Tech or General
                   |
          Conditional Handover
              /          \
             /            \
            v              v
       Tech Writer     General Writer
          Agent            Agent
             \              /
              \            /
               v          v
             Final LinkedIn
                  Post
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | Building LLM chains and agent workflow |
| Groq API | Accessing the language model |
| GPT-OSS 120B | Topic classification and content generation |
| Google Colab | Development and execution environment |

## Demonstration

The system is demonstrated using two examples.

### Example 1: Technology Topic

**Input:**
- Topic: Artificial Intelligence in Healthcare
- Language: English

**Expected Routing:**
- Router Classification: Tech
- Selected Agent: Tech Writer Agent

**Output:** A professional LinkedIn post about the role of artificial intelligence in healthcare, written in English.

### Example 2: General Topic

**Input:**
- Topic: Importance of Time Management
- Language: Bengali

**Expected Routing:**
- Router Classification: General
- Selected Agent: General Writer Agent

**Output:** A professional LinkedIn post about the importance of time management, written in Bengali.

## Installation and Execution

### 1. Install Dependencies

```bash
pip install -U langchain langchain-core langchain-groq
```

### 2. Configure Groq API Key

Obtain an API key from [Groq Console](https://console.groq.com/keys).

Set the API key securely in Google Colab:

```python
import os
import getpass

os.environ["GROQ_API_KEY"] = getpass.getpass(
    "Enter your Groq API Key: "
)
```

### 3. Initialize the Language Model

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.7
)
```

### 4. Run the Notebook

Open `linkedin_agent.ipynb` in Google Colab and execute the cells sequentially to initialize the LLM, create the agents, implement routing, and generate LinkedIn posts.

## Project Structure

```text
linkedin-post-generator-langchain/
│
├── linkedin_agent.ipynb
├── README.md
└── requirements.txt
```

## Project Outcome

This project demonstrates how multiple specialized LLM chains can work together through conditional routing to automate content generation.

It highlights practical applications of LangChain prompt templates, LLM integration, topic classification, conditional logic, and multi-agent workflow design.
