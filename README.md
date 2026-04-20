# 🧠 ELI5 Explainer

A simple, elegant web app that explains complex topics like you're five years old (ELI5).
Just type any topic and get a clear, friendly, easy-to-understand explanation in seconds.

---

## ✨ Features

* 🎯 Explain any complex topic in simple terms
* ⚡ Fast AI-powered responses using Groq API
* 🎨 Clean, modern UI with smooth interactions
* ⌨️ Supports both button click and Enter key
* 📱 Fully responsive design

---

## 🚀 Demo

Type topics like:

* "Black holes"
* "Inflation"
* "How the internet works"

…and get instant simplified explanations.

---

## 🛠️ Tech Stack

* HTML5
* CSS3 (Modern UI with gradients & glassmorphism)
* Vanilla JavaScript
* Groq API (`llama-3.3-70b-versatile` model)

---

## 📂 Project Structure

```
.
├── index.html   # Main application file (UI + logic)
```

---

## ⚙️ Setup & Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/eli5-explainer.git
   ```

2. Open the project:

   ```bash
   cd eli5-explainer
   ```

3. Run the app:

   * Simply open `index.html` in your browser

---

## 🔑 API Configuration

⚠️ **Important:**
The API key is currently hardcoded in the script.

```js
const GROQ_API_KEY = "your_api_key_here";
```

👉 For security:

* Do NOT expose API keys in production
* Use a backend or environment variables instead

---

## ⚠️ Error Handling

* Shows user-friendly messages for:

  * Empty input
  * API errors
  * Rate limits (429 errors)

---

## 💡 Future Improvements

* 🔒 Move API calls to backend (Node.js / serverless)
* 📝 Add explanation history
* 🎤 Voice input support
* 🌍 Multi-language explanations
* 🎚️ Difficulty level selector (ELI5 → Advanced)

---

## 🤝 Contributing

Feel free to fork and improve the project!

1. Fork the repo
2. Create a new branch
3. Make changes
4. Submit a pull request

---

## 📄 License

This project is open-source and available under the MIT License.

---

## ❤️ Inspiration

Built to make learning simple, friendly, and accessible for everyone.
