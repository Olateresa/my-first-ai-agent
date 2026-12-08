My First AI Agent

A beginner-friendly tool-using AI agent built in Python using Google Colab and the Gemini API.

Project Overview

My First AI Agent is a learning project that demonstrates how an AI system can classify user requests, route supported tasks to tools, handle unsupported requests, and respond safely when errors occur.

Features

- AI-powered request classification
- Safe calculator tool for addition, subtraction, multiplication, and division
- Input validation, including protection against division by zero
- Basic conversational responses
- Handling of unsupported operations and requests
- Graceful handling of AI service errors
- Automated calculator and classifier test runners

Technologies

- Python
- Google Colab
- Google Gen AI SDK
- Gemini API

Testing

The current prototype has passed these component tests:

- Calculator: 9 test cases
- Request classifier: 3 test cases
- Total: 12 passing component checks in the latest combined run

Additional manual checks have covered blank input, unsupported requests, and simulated service failures.

These results describe the tests performed so far; they do not guarantee that every AI response will be correct.

Running the Project

The prototype was developed in Google Colab. To run it, open the notebook, configure your Gemini API key securely using Colab Secrets, and execute the setup and function-definition cells in order.

Never publish API keys, passwords, or other secrets in this repository.

Current Status

Learning prototype — under development.

Learning Goals

This project helps me practise Python functions, AI request classification, tool use, input validation, error handling, and automated testing as I develop my AI agent-building skills.
