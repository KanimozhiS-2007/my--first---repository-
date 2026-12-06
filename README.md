my--first---repository-
 AI-Core
  Day-01
 1_groq_demo.py: single prompt and response
 2_groq_message_response.py: stateless calls, system rule sent each time
 3_groq_chat.py: multi-turn chat that remembers earlier turns
 request_api.py: same API call using raw HTTP requests
 Ollama: ran llama3.2 locally


Day 2 Assignment: Support-Ticket Classifier
 What I Did
1. Wrote 5 fictional support tickets and labeled them before running the model.
2. Tested two prompts on the same 5 tickets, using the same model and settings:
   Zero-shot no examples
   Few-shot 2 labeled examples
3. Took one prompt and added a JSON template, then reran all 5 tickets and counted the valid JSON responses.
