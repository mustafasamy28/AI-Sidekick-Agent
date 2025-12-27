# AI Sidekick Agent - LangGraph Personal Assistant

An intelligent, autonomous AI assistant powered by [LangGraph](https://github.com/langchain-ai/langgraph) that can complete complex tasks using a variety of tools. The Sidekick agent uses a sophisticated state graph architecture with self-evaluation capabilities to ensure tasks are completed according to your success criteria.

## 🎯 Overview

AI Sidekick Agent is a personal co-worker that autonomously completes tasks by using tools, evaluating its work, and iterating until success criteria are met. Built on LangGraph's state graph architecture, it features a worker-evaluator pattern that ensures high-quality task completion.

## ✨ Features

- **Autonomous Task Completion**: Works independently until success criteria are met
- **Self-Evaluation**: Built-in evaluator agent that reviews work quality
- **Rich Tool Suite**: 
  - Web browsing with Playwright
  - File management (read, write, list files)
  - Web search via Serper API
  - Wikipedia queries
  - Python code execution
  - Push notifications
- **State Graph Architecture**: LangGraph-based workflow with conditional routing
- **Memory & Checkpointing**: Persistent conversation memory across sessions
- **Interactive Gradio UI**: User-friendly web interface
- **Success Criteria Tracking**: Customizable success criteria for each task
- **Iterative Improvement**: Automatically retries with feedback when criteria aren't met

## 🏗️ Architecture

The system uses a LangGraph state graph with three main nodes:

```mermaid
graph LR
    A[User Input] --> B[Worker Node]
    B --> C{Tool Calls?}
    C -->|Yes| D[Tools Node]
    C -->|No| E[Evaluator Node]
    D --> B
    E --> F{Success Criteria Met?}
    F -->|No| B
    F -->|Yes| G[End]
    F -->|User Input Needed| G
```

### Graph Nodes

1. **Worker Node**: Main agent that processes tasks and decides on tool usage
2. **Tools Node**: Executes tool calls (web browsing, file operations, search, etc.)
3. **Evaluator Node**: Reviews work quality and checks success criteria

## 🛠️ Tools Available

### Web Browsing
- **Playwright Browser Toolkit**: Navigate websites, click buttons, fill forms, extract content
- Full browser automation capabilities

### File Management
- Read files from sandbox directory
- Write files to sandbox directory
- List directory contents
- File operations in isolated sandbox environment

### Web Search
- **Serper API**: Real-time web search for current information
- **Wikipedia**: Query Wikipedia for encyclopedic information

### Code Execution
- **Python REPL**: Execute Python code with print() output capture
- Useful for calculations, data processing, and testing

### Notifications
- **Pushover Integration**: Send push notifications when tasks complete

## 📋 Prerequisites

- Python >=3.10
- OpenAI API key
- Serper API key (optional, for web search)
- Pushover credentials (optional, for notifications)
- Playwright browsers (installed automatically)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/mustafasamy28/ai-sidekick-agent.git
   cd ai-sidekick-agent
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install Playwright browsers**
   ```bash
   playwright install chromium
   ```

5. **Set up environment variables**
   Create a `.env` file:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   SERPER_API_KEY=your_serper_api_key_here  # Optional
   PUSHOVER_USER=your_pushover_user_key_here  # Optional
   PUSHOVER_TOKEN=your_pushover_token_here  # Optional
   ```

## 🚀 Usage

### Running the Application

Start the Gradio web interface:

```bash
python app.py
```

The application will open in your browser automatically.

### Using the Sidekick

1. **Enter your request**: Type what you want the Sidekick to do
2. **Set success criteria**: Define what "success" means for your task
3. **Click "Go!"**: The Sidekick will work autonomously until criteria are met
4. **Review results**: The evaluator provides feedback on completion

### Example Tasks

- "Research the latest news about AI and write a summary to a file"
- "Find information about Python async programming and create a markdown guide"
- "Search for the current price of Bitcoin and send me a notification"
- "Write a Python script that calculates Fibonacci numbers and save it"
- "Browse a website and extract specific information"

## 📁 Project Structure

```
.
├── app.py                    # Gradio web interface
├── sidekick.py               # Main Sidekick agent implementation
├── sidekick_tools.py         # Tool definitions and setup
├── sandbox/                  # Isolated directory for file operations
├── requirements.txt          # Python dependencies
├── .env.example              # Environment variables template
└── README.md                 # This file
```

## 🔄 Workflow

1. **User Input**: User provides task and success criteria
2. **Worker Processing**: Worker agent analyzes task and decides on actions
3. **Tool Execution**: If tools are needed, they're executed
4. **Evaluation**: Evaluator reviews work against success criteria
5. **Iteration**: If criteria not met, worker receives feedback and retries
6. **Completion**: When criteria are met or user input needed, process ends

## 🧠 State Management

The agent maintains state including:
- **Messages**: Conversation history
- **Success Criteria**: User-defined completion criteria
- **Feedback**: Evaluator feedback on previous attempts
- **Status Flags**: Whether criteria met, user input needed, etc.

## ⚙️ Configuration

### Customizing Success Criteria

Define clear, measurable success criteria for best results:
- ✅ Good: "Write a 500-word article about AI to a markdown file"
- ❌ Bad: "Do something about AI"

### Tool Configuration

Modify `sidekick_tools.py` to:
- Add custom tools
- Configure tool parameters
- Adjust browser settings

## 🔍 Use Cases

- **Research Assistant**: Gather information and create reports
- **Content Creation**: Write articles, guides, and documentation
- **Data Collection**: Scrape and organize web data
- **Code Generation**: Write and test Python scripts
- **Task Automation**: Automate repetitive web-based tasks
- **Information Synthesis**: Combine information from multiple sources

## 🛠️ Technology Stack

- **LangGraph**: State graph orchestration framework
- **LangChain**: LLM framework and tool integration
- **OpenAI API**: GPT-4o-mini for agent reasoning
- **Playwright**: Browser automation
- **Gradio**: Web UI framework
- **Serper API**: Web search
- **Pushover**: Push notifications
- **Python**: Core programming language

## ⚠️ Important Notes

- **Sandbox Environment**: File operations are limited to the `sandbox/` directory for security
- **Browser Automation**: Playwright runs in non-headless mode by default (visible browser)
- **API Costs**: Tool usage may incur API costs (Serper, OpenAI)
- **Code Execution**: Python REPL executes code in a controlled environment
- **Memory**: Conversation state is persisted using LangGraph checkpoints

## 🎓 Learning Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LangChain Documentation](https://python.langchain.com/)
- [Playwright Documentation](https://playwright.dev/python/)
- [Gradio Documentation](https://gradio.app/docs/)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Mostafa Samy**

- LinkedIn: [mostafa-samy](https://www.linkedin.com/in/mostafa-samy-9b95711a7/)
- Portfolio: [mostafa-samy.vercel.app](https://mostafa-samy.vercel.app/)

## 🙏 Acknowledgments

- Built with [LangGraph](https://github.com/langchain-ai/langgraph) - Powerful state graph framework
- Powered by OpenAI API
- Browser automation by [Playwright](https://playwright.dev/)
- Web search by [Serper](https://serper.dev)

## 🔒 Security Considerations

- File operations are sandboxed to the `sandbox/` directory
- Python code execution is isolated
- Browser automation runs in controlled environment
- API keys should be kept secure and never committed

---

**Note**: This project demonstrates advanced agentic AI capabilities using LangGraph's state graph architecture. It showcases expertise in autonomous agents, tool orchestration, self-evaluation systems, and interactive AI applications.

