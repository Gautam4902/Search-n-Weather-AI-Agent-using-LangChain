Langchain Agent
A minimal LangChain-based agent project built for experimentation and learning. This repository demonstrates how to set up a Python environment, install dependencies, and run a simple agent-driven application using environment-based API keys.

Features
Simple LangChain agent scaffold
Environment variable support via .env
Example app entrypoints: app.py, main.py
Notebook research work in research/agent_demo.ipynb
Technology
Python 3.11
LangChain
OpenAI API
dotenv for environment configuration
Architecture
This repository is organized as a small Python agent project:

app.py - Primary application script for launching the agent logic.
main.py - Secondary entrypoint, typically used for testing or demo execution.
requirements.txt - Python dependencies required to run the project.
.env - Local environment variables containing API keys.
research/agent_demo.ipynb - Jupyter notebook for experimentation and development notes.
The application follows a simple architecture:

Load configuration from .env.
Initialize the agent and language model client.
Execute the agent workflow through app.py or main.py.
