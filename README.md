# Food Delivery Chatbot

An end-to-end food delivery web application with an integrated **Dialogflow** conversational chatbot, a **FastAPI** webhook backend deployed on **Render**, and a cloud **MySQL** database hosted on **Raff**.

Users can browse the menu, place new food orders, add or remove items, complete orders, and track existing order statuses directly through the chat widget.

## Live Demo

Try out the deployed application here:
**[Food Delivery Chatbot — Live App](https://food-delivery-chatbot-gus9.onrender.com/frontend/home.html)**

> **Note:** Because the backend runs on Render's free tier, the server sleeps after 15 minutes of inactivity. If it has been idle, please allow 30–60 seconds for the first response to wake up.

### Sample Prompts to Try
- `"New order"`
- `"I want 2 Pav Bhaji and 1 Mango Lassi"`
- `"Remove 1 Pav Bhaji"`
- `"That's all, complete my order"`
- `"Track order 40"` or `"Track order 41"`

---

## Tech Stack

- **Frontend:** HTML, CSS, Dialogflow Messenger widget
- **NLP / Chatbot:** Google Dialogflow ES
- **Backend:** Python, FastAPI, Uvicorn
- **Database:** Cloud MySQL 8.4 (Raff) with `mysql-connector-python`
- **Deployment:** Render (Web Service) & GitHub

---

## Architecture

```text
User (Browser / Dialogflow Messenger)
        │
        ▼
  Dialogflow ES Agent
        │  (POST / webhook)
        ▼
  FastAPI Backend on Render
        │  (SSL MySQL connection)
        ▼
  Raff Cloud MySQL (`defaultdb`)
