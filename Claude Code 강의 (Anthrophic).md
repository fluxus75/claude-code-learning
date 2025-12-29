### 1. 동일 에러/실수를 CC가 반복할 때

One of the most powerful applications of the escape technique is fixing repetitive errors. When Claude makes the same mistake repeatedly across different conversations, you can:

- Press Escape to stop the current response
- Use the # shortcut to add a memory about the correct approach
- Continue the conversation with the corrected information

### 2. 중간에 에러 처리를 하고 다시 원래 대화로 돌아갈 때
You can rewind the conversation by pressing **Escape twice**. This shows you all the messages you've sent, allowing you to jump back to an earlier point and continue from there. This technique helps you:

- Maintain valuable context (like Claude's understanding of your codebase)
- Remove distracting or irrelevant conversation history
- Keep Claude focused on the current task
- 뭔가 처리하다가 이사한 에러를 만나 그거 해결하다가 길어져서 중간에 context가 생기는 경우, 그 에러 해결이 되면 Esc Esc 하여 다시 원래 문제의 대화로 돌아가는 기법

### 3. custom command
1) how to make
	- 1. Find the `.claude` folder in your project directory
	- 2. Create a new directory called `commands` inside it
	- 3. Create a new markdown file with your desired command name (like `audit.md`)

### 4. MCP 서버 추가
1) 추가하는 법
	- claude mcp add playwright npx @playwright/mcp@latest
 2) permission 관리
	 - mcp__ 과 같이 '\_'를 두 번 붙인다.
		 `{ "permissions": { 
				"allow": ["mcp__playwright"], 
				"deny": []
			} 
		 }`
-
### 5. Github integration
To get started, run `/install-github-app` in Claude. This command walks you through the setup process:

- Install the Claude Code app on GitHub
- Add your API key
- Automatically generate a pull request with the workflow files

The generated pull request adds two GitHub Actions to your repository. Once merged, you'll have the workflow files in your `.github/workflows` directory.

- Be explicit about tool permissions when using MCP servers