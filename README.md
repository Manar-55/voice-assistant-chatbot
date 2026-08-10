# 🤖voice-assistant-chatbot
A voice assistant chatbot built with HTML, CSS, JavaScript, PHP, and the Gemini API.

## ✨ Features
- 🎤 Voice input using Speech Recognition
- 🤖 AI-generated responses using Gemini API
- 🔊 Text-to-Speech
- 💬 Interactive chat interface
- 🔐 API key protection through PHP
- 🌐 Deployed on InfinityFree

## 🛠️ Technologies
HTML • CSS • JavaScript • PHP • Gemini API • Speech Recognition API • Speech Synthesis API • InfinityFree • GitHub


## ⚙️ How It Works
The user speaks through the microphone, Speech Recognition converts the voice into text, JavaScript sends the request to the PHP backend, PHP communicates with Gemini, and the response is displayed and spoken back to the user. 🔊


## 🐛 Errors & Fixes

🚫 403 Forbidden Error  
The backend file `chat.php` was blocked by the server and returned a 403 Forbidden error when the application tried to access it.  
✅ Fix: The file was renamed from `chat.php` to `assistant.php`.

🤖 Gemini Model Error  
The original Gemini model used in the project was no longer suitable for the application.  
✅ Fix: The model was changed from `gemini-2.0-flash` to `gemini-3.6-flash`.

📂 PHP Configuration Path Error  
The PHP backend could not correctly locate the `config.php` file because the path was incorrect.  
✅ Fix: The path was changed from `require __DIR__ . '/../config.php';` to `require __DIR__ . '/config.php';`.

🔗 Backend Connection Error  
The frontend was still trying to send requests to the old backend file after it was renamed.  
✅ Fix: `const BACKEND_URL = "api/chat.php";` was changed to `const BACKEND_URL = "assistant.php";`.

🔑 Missing API Key  
The backend could not communicate with Gemini without an API key.  
✅ Fix: A Gemini API key was added to `config.php`. The actual key is not included in the repository for security reasons. 🔒

## 🌐 Deployment
The project files were uploaded to InfinityFree and tested through the website domain. After fixing the backend file, Gemini model, PHP configuration path, backend URL, and API key, the application successfully connected the frontend, PHP backend, and Gemini API. ✅

## 🧪 Testing
The final version was tested for voice recognition, backend communication, Gemini responses, text-to-speech, and deployment. 🚀


## 🌐 Live Website

[🚀 Open the Voice Assistant Chatbot](https://maaaaaaa.infinityfreeapp.com/)

## 🖼️ Project Preview

![Voice Assistant Chatbot](screenshot.png)

## 🎥 Demo Video

[▶️ Watch the Demo Video](https://drive.google.com/file/d/17qVhNnaHIe45figQQ8rc343GXMc_vDuT/view?usp=sharing)



⭐ Built with HTML, CSS, JavaScript, PHP & Gemini API
