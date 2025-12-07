# AI-Powered Code Debugger

## 🔥 Overview
An intelligent code debugging tool powered by DeepSeek-R1 (via Ollama) that analyzes buggy code, identifies issues, suggests fixes, and provides explanations. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for developers, students, and programming teams who need AI-assisted debugging and code analysis.

The application demonstrates advanced code analysis capabilities with AI-powered bug detection, making it ideal for learning programming, debugging complex issues, and improving code quality.

## 🎯 Key Features
- **Multi-Language Support**: Supports Python, JavaScript, Java, C++, and more
- **Bug Identification**: Automatically identifies errors, bugs, and potential issues
- **Fix Suggestions**: Provides corrected code with explanations
- **Code Analysis**: Analyzes code structure and logic for improvements
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate debugging assistance

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User pastes buggy code and selects programming language via Gradio UI or POST request
- Application sends code to local Ollama instance running DeepSeek-R1 model
- LLM analyzes the code, identifies bugs, and suggests fixes with explanations
- Debugging output with corrected code and explanations is returned
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-code-debugger.git
cd ai-code-debugger
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python code_debugger.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `code_debugger.py`
2. Paste your buggy code
3. Select the programming language
4. Click submit to get debugging suggestions and fixes

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── code_debugger.py      # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Supported Languages**: Python, JavaScript, Java, C++

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

