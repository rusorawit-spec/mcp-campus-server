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
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
git add .
git commit -m "Add error handling and test cases"
git push
git init
git branch -M main

# Commit ที่ 1: ตั้งค่าโครงสร้างเริ่มต้น
git add .gitignore requirements.txt README.md
git commit -m "chore: initialize project structure and dependencies"

# Commit ที่ 2: โค้ดหลัก MCP Server (2 Tools, 2 Resources, 2 Prompts + Error Handling)
git add server.py
git commit -m "feat: implement Smart Campus Assistant tools, resources, prompts, and error handling"

# Commit ที่ 3: ไฟล์ทดสอบ JSON และ OpenAPI Schema
git add test_requests.json openapi.yaml
git commit -m "test: add JSON-RPC test requests and OpenAPI schema"

# เชื่อมต่อและอัปโหลดขึ้น GitHub
git remote add origin https://github.com/<username-ของคุณ>/<ชื่อ-repo-ของคุณ>.git
git push -u origin main
