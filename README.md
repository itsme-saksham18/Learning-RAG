# This is the repository I created for learning RAG

_Resource Link_ : https://youtu.be/71MW5WeHdz8?si=ulcwqtyCWN9PjSKn

---
## Series of things I learned about

### **1. UV** : 
- UV is a python package manager that runs out in the terminal and replaces pip
- To install it in your environment you must install python before hand
- Run this command __*pip install uv*__

### **2. Initializing Project and virtual environment using UV**:
- use __*uv init*__ to initiate with project then all the required setup will appear on own such as src/, .github, .gitignore, .python-version, .pyproject.toml and so on
- Now put on command __*uv venv <<Y>Your virtual environment name>*__
and activate it using command shown


### **3. Notebook** : 
- created notebook using .ipyb extension and picked up an environment by clicking on the select kernel > Select python environment


### **4. Over to you Mr. project** : 
- Installed dotenv __*uv add dotenv*__

### **5. Langchain** : 
Opensource framework (python/JS/TS) for building applications and AI agents powered by LLMs
universal syntax

---
### Terminal installations : 
- uv add langchain_core
- uv add langchain_community
- uv add langchain_google_genai
- uv pip freeze > requirements.txt `for moving installs to requirements.txt`
- uv add requirements.txt --dev `-- dev to signify development`
