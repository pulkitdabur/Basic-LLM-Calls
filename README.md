# Basic LLM Calls with LangChain Groq

A simple Python project demonstrating how to use LangChain with the Groq API to interact with the Llama 3.3 70B model for language translation tasks.

## Overview

This project showcases a basic implementation of:
- Setting up the LangChain Groq integration
- Creating an LLM instance using the Llama-3.3-70B model
- Building chat messages with system and human prompts
- Invoking the LLM and processing responses

## Features

✨ **Key Features:**
- Integration with Groq API for fast LLM inference
- Uses Llama-3.3-70B-Versatile model
- Demonstrates English to German translation
- Clean and simple example code using LangChain framework

## Prerequisites

Before running this project, ensure you have:
- Python 3.8 or higher
- pip (Python package manager)
- A Groq API key (get one at [groq.com](https://console.groq.com/home))

## Installation

1. **Clone or download this repository**

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your Groq API key:**
   ```bash
   export GROQ_API_KEY="your_api_key_here"
   ```
   
   Alternatively, you can set it in your code or environment configuration.

## Project Structure

```
.
├── basic_llm_call.ipynb    # Main Jupyter notebook with the implementation
├── requirements.txt         # Project dependencies
└── README.md               # This file
```

## Usage

### Running the Notebook

1. **Start Jupyter:**
   ```bash
   jupyter notebook
   ```

2. **Open `basic_llm_call.ipynb`**

3. **Run the cells in order:**
   - Cell 1: Install dependencies
   - Cell 2: Define the model name
   - Cell 3: Initialize the ChatGroq LLM instance
   - Cell 4: Set up system and human prompts
   - Cell 5: Invoke the LLM and get the translation

### Example Output

When you run the final cell, you'll see the German translation of "Good Morning":
```
Guten Morgen
```

## Code Walkthrough

```python
from langchain_groq import ChatGroq

# Define the model to use
LLM_MODEL_NAME = "llama-3.3-70b-versatile"

# Initialize the LLM
llm = ChatGroq(model=LLM_MODEL_NAME)

# Set up prompts
system_prompt = "You are a helpful assistant that translates English to german. Translate the user sentence."
human_prompt = "Good Morning"

# Create message structure
messages = [
    ("system", system_prompt),
    ("human", human_prompt),
]

# Invoke the LLM
ai_msg = llm.invoke(messages)
print(ai_msg.content)
```

## Dependencies

- **langchain-groq**: LangChain integration for Groq API
- **langchain-core**: Core LangChain functionality (installed with langchain-groq)

See `requirements.txt` for exact versions.

## Troubleshooting

### ModuleNotFoundError: No module named 'langchain_groq'

**Solution:** Install the package directly in your notebook kernel:
```python
!pip install langchain-groq
```

### GROQ_API_KEY not set

**Solution:** Ensure your API key is set as an environment variable:
```bash
export GROQ_API_KEY="your_key_here"
```

Or set it programmatically:
```python
import os
os.environ["GROQ_API_KEY"] = "your_key_here"
```

## Next Steps

You can extend this project by:
- 🌐 Translating to different languages
- 🔄 Building a multi-turn conversation system
- 📝 Implementing different system prompts (summarization, Q&A, etc.)
- 💾 Adding prompt templates and chains
- 🧪 Creating a full chat application with memory

## Resources

- [Groq Platform](https://groq.com)
- [LangChain Documentation](https://python.langchain.com)
- [Llama Model Documentation](https://llama.meta.com)

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork, modify, and improve this project. Contributions are welcome!

---

**Happy coding! 🚀**
