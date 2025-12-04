# 🍽️ AI Waiter

An AI-powered restaurant waiter agent built with **LangChain** and **LangGraph**, capable of interacting with customers, answering questions about the menu, and providing friendly, conversational responses. The agent integrates with **OpenAI GPT-based language models** and uses **FAISS** for efficient document retrieval.

---

## 🚀 Features

- Greets customers and initiates conversations.
- Evaluates whether customer questions are appropriate for a restaurant waiter.
- Retrieves relevant menu items from an Excel file using embeddings and similarity search.
- Provides concise, waiter-style answers to customer questions.
- Handles off-topic questions gracefully.
- Visualizes the agent’s workflow using **LangGraph**.

---

## 📂 Data

The agent uses an Excel file containing the restaurant menu.  
Example: `dim sum montijo.xlsx`

Data is loaded with:

```python
from langchain_community.document_loaders import UnstructuredExcelLoader

loader = UnstructuredExcelLoader("dim sum montijo.xlsx", mode="elements")
data = loader.load()
```

---

## ⚙️ Workflow Overview

The agent’s workflow is defined using **StateGraph**:

1. **Greetings** → Welcomes the customer and captures their question.
2. **Check Question** → Determines if the question is appropriate.
3. **Topic Router** → Routes to either:
   - **Retrieve Docs** → Finds relevant menu items using FAISS.
   - **Off-topic Response** → Politely declines irrelevant questions.
4. **Generate Answer** → Produces a waiter-style response using GPT.
5. **End** → Conversation concludes.

Workflow graph visualization:

```python
display(Image(app.get_graph(xray=True).draw_mermaid_png()))
```

---

## 🛠️ Tech Stack

- **LangChain** – LLM orchestration
- **LangGraph** – Workflow graph construction
- **OpenAI GPT Models** – Conversational intelligence
- **FAISS** – Vector similarity search
- **Unstructured** – Document loading
- **Google Colab** – Development environment

---

## ▶️ Usage

Run the notebook in Google Colab:

```python
result = app.invoke({"start": True}, {"recursion_limit": 50})
```

The agent will:

- Greet the customer
- Process their question
- Retrieve menu information
- Provide a friendly, waiter-style response

---

## 📊 Example Interaction

**Customer:**  
"Do you have vegetarian dim sum options?"

**AI Waiter:**  
"Yes, we have several vegetarian dim sum dishes, including steamed vegetable dumplings and tofu rolls."

---

## 📈 Future Improvements

- Add memory persistence across sessions.
- Support multi-language menus and customer queries.
- Integrate with real-time restaurant ordering systems.

---

## 🤖 Agent Flow

![Agent Flow](agent-flow.png)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.
