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

Day-03 Assignment Retrieval -Augmented Generation(rag)
Section 5: Change TOP_K

I set SHOW_EVIDENCE = True and ran the three customer tickets with TOP_K = 1 and then with TOP_K = 2, using both keyword and vector retrieval. For Ticket 1 with keyword search, TOP_K = 1 retrieved only POL-02, so the expected policy was missing, and the model wrongly asked the customer for proof of the duplicate charge, which POL-02 does not say. With TOP_K = 2, POL-01 was also retrieved, and the answer correctly stated the 100% refund, the 14 calendar day reporting window, the original payment method, and the 5 business day timeline. This was the improvement.

For Ticket 2 with keyword search, both settings returned "No match", so a larger TOP_K did not help because the ticket shares no keywords with the policies. For Ticket 3, TOP_K = 2 only added POL-01, which is unrelated to account lockouts. Vector search retrieved POL-01 for Ticket 2 and POL-03 for Ticket 3 at both settings.

I checked three claims against the policy text. The Ticket 1 keyword answer at TOP_K = 2 matched POL-01, so I verified it. The Ticket 2 vector answer counted the 14 days from the second transaction notification, but POL-01 counts from the transaction date, so I rejected it. The Ticket 3 answer mentioned a "Forgot Password" link, but POL-03 only says support can trigger a reset link to the verified email, so I rejected that too.

Section 6: More context is not always better

I answered Ticket 1 twice, first with all five policies (hits = CHUNKS) and then with only POL-01. To run this cell, I added POLICY_BY_ID = {c["id"]: c for c in CHUNKS}. Both answers correctly stated the 100% refund, the 14 calendar days, the original payment method, and the 5 business days. The all-five answer also added a vague line, "follow the reporting process as outlined", which the policy does not describe. In this run, the extra policies did not cause a factual error, and since it was only one run, it does not prove that extra context causes errors.

Day-03 Tool Calling and Model Context Protocol

LLM + MCP Support Assistant

About this project

In this project, I built a customer support assistant. It uses an AI model and MCP tools. I worked on it in a Jupyter notebook.

The assistant helps with refund and account questions for a made-up company called AcmeCloud. All the data is fake.

What I used

* Python and Jupyter Notebook
* Qwen2.5 model (3B on GPU, 1.5B on CPU)
* MCP (Model Context Protocol)
* transformers, torch and jsonschema

What I did

1. I tested the model without tools. It could not know the real refund status, so it should not guess.
2. I added function calling. The model asks for a tool, and my code runs it.
3. I built an MCP server called acme_server.py. It has tools, a resource and a prompt.
4. I connected the notebook to the server using stdio.
5. I found the tools through MCP and called one directly, without the model.
6. I let the model use the found tools with the same assistant code.

How it works

1. A user asks a question.
2. The model asks for a tool.
3. My code checks the request.
4. My code decides if the tool is allowed.
5. The tool runs on the MCP server.
6. The model reads the result and answers.

Tools
 get_refund_status looks up a refund.
 unlock_account unlocks a customer account.
