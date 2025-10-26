# 💬 BlenderBot Chatbot

A simple conversational AI built using **Facebook’s BlenderBot 400M Distilled** model from the Hugging Face Transformers library.  
This chatbot can remember context across turns and generate human-like responses for open-ended dialogue.

---

## 🧠 Features
- Context-aware chat using a lightweight `Conversation` class  
- Powered by **Hugging Face Transformers** and **PyTorch**  
- Generates natural text responses with **BlenderBot 400M Distilled**  
- Easily extensible for custom chatbot applications  

---

## 🚀 Getting Started

### 1. Clone this repository
```bash
git clone https://github.com/your-username/blenderbot-chatbot.git
cd blenderbot-chatbot

3. Install dependencies

Install all required packages:
pip install -r requirements.txt
Or manually:

pip install torch transformers tf-keras

🧩 Code Overview
Conversation Class

Maintains the conversation history between the user and the chatbot:

class Conversation:
    def __init__(self):
        self.messages = []

    def add_message(self, role, content):
        self.messages.append({"role": role, "content": content})

    def get_prompt(self):
        prompt = ""
        for msg in self.messages:
            prompt += f"{msg['role'].capitalize()}: {msg['content']}\n"
        prompt += "Bot:"
        return prompt



🧠 Model Details

Model: facebook/blenderbot-400M-distill
Framework: Hugging Face Transformers

Language: English
Use Case: Open-domain conversation

⚙️ Customization

You can easily:

Replace the model with another conversational model (e.g., facebook/blenderbot-1B-distill)

Extend the Conversation class to include message timestamps or sentiment tracking

Deploy as an API or integrate into a web interface using Flask or Streamlit

📜 License

This project is licensed under the MIT License
.

🤝 Contributing

Contributions are welcome!
Feel free to open an issue or submit a pull request.