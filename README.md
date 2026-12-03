__pycache__/
*.py[cod]
.venv/
venv/
.env
*.log
git init
git add .
git commit -m "Initial Smart Campus Assistant MCP server"
git branch -M main
git remote add origin https://github.com/[http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp)
git push -u origin main
git add .
git commit -m "Add error handling and test cases"
git push
git init
git branch -M main

# Commit to 1: Do the file
git add .gitignore requirements.txt README.md
git commit -m "chore: initialize project structure and dependencies"

# Commit to 2: Main code MCP Server (2 Tools, 2 Resources, 2 Prompts + Error Handling)
git add server.py
git commit -m "feat: implement Smart Campus Assistant tools, resources, prompts, and error handling"

# Commit to 3: test file JSON และ Open API Schema
git add test_requests.json openapi.yaml
git commit -m "test: add JSON-RPC test requests and OpenAPI schema"

# Connect and uploads up to GitHub
git remote add origin https://github.com[http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp)
git push -u origin main
