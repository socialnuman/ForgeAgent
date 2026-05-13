# ForgeAgent

Terminal-based AI coding assistant powered by LangChain, Gemini, and Rich.

ForgeAgent can:
- Navigate directories
- Read files
- Create and edit files
- Create folders
- Stream AI responses in real time
- Display beautiful terminal output using Rich

---

## Features

- ⚡ Gemini 2.5 Flash integration
- 🧠 LangChain agent architecture
- 📂 File system tools
- 🛠️ Directory management
- 🎨 Rich terminal UI
- 🔄 Streaming responses
- 🔐 Environment variable support with dotenv

---

## Demo

```bash
Enter your query: create a notes folder and add todo.txt
```

Example output:

```bash
🔧 Using tool: create_directory
🗒️ Tool Result:
Successfully created directory notes

🔧 Using tool: write_file
🗒️ Tool Result:
File todo.txt created successfully.
```

---

## Project Structure

```bash
.
├── main.py
├── .env
├── requirements.txt
└── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/forgeagent.git
cd forgeagent
```

### 2. Create virtual environment

```bash
python -m venv venv
```

Activate environment:

#### Windows

```bash
venv\Scripts\activate
```

#### macOS/Linux

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
GOOGLE_API_KEY=your_google_api_key
```

---

## Run the Agent

```bash
python main.py
```

---

## Example Queries

```text
List files in this directory
```

```text
Create a folder called src/components
```

```text
Read app.py
```

```text
Create a README file for my project
```

---

## Tech Stack

- Python
- LangChain
- Google Gemini
- Rich
- python-dotenv

---

## Future Improvements

- Command history
- Multi-file editing
- Syntax highlighting
- Sandboxed execution
- Memory support
- MCP integration
- Voice commands
- Git integration

---

## License

MIT License

---

## Acknowledgements

Built using:
- LangChain
- Google Gemini
- Rich