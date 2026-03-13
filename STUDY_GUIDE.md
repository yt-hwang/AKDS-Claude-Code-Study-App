# Claude Code Study Guide

A step-by-step learning guide in checklist format. Start at the level that matches your experience.

---

## Level 1: Beginner

> A foundational course for those new to Claude Code.

### 1.1 Environment Setup

- [ ] **Install Node.js**
  - Claude Code requires Node.js 18 or higher.
  - Install the LTS version from [nodejs.org](https://nodejs.org).
  - Verify installation: `node --version`

- [ ] **Install Claude Code**
  - Run `npm install -g @anthropic-ai/claude-code` in your terminal.
  - Verify installation: `claude --version`

- [ ] **Set Up API Key or Subscription Auth**
  - You will need to log in or enter an API key on first run.
  - Run `claude` and follow the authentication prompts.

### 1.2 Learn Basic Commands

- [ ] **Launch Claude Code**
  - Navigate to your project folder and type `claude` to start an interactive session.
  - You can ask questions or request tasks in natural language.

- [ ] **Try the `/help` Command**
  - View the list of available slash commands and help information.
  - Take a moment to read through all the available commands.

- [ ] **Try the `/clear` Command**
  - Resets the current conversation context.
  - Useful when switching to a new topic.

- [ ] **Interrupt with Ctrl+C**
  - Press Ctrl+C while Claude is working to stop the current task.
  - Use it immediately when you feel things are going in the wrong direction.

### 1.3 File Basics

- [ ] **Request File Reading**
  - Use natural language like "Read this file" or "Show me the contents of package.json".
  - Claude uses the Read tool to read and explain file contents.

- [ ] **Request File Creation**
  - Ask "Create an index.html file" and Claude will generate a new file.
  - Claude shows the content for your approval before writing.

- [ ] **Request File Edits**
  - Ask "Rename this function" or "Fix this bug".
  - Claude shows changes in diff format so you can see what will change.

- [ ] **Understand the Permission System**
  - Claude asks for approval before modifying files or running commands.
  - Options include `Allow once` and `Allow always`.
  - Start by reviewing each action individually.

### 1.4 Basic Git Integration

- [ ] **Check Git Status**
  - Ask "Check the git status" and Claude will show you the current changes.

- [ ] **Request a Commit**
  - Ask "Commit the changes" and Claude will write an appropriate commit message.
  - You can also use the `/commit` slash command.

- [ ] **Understand Git Diff**
  - Learn to read the diffs Claude shows you.
  - `+` indicates added lines, `-` indicates removed lines.

### 1.5 Simple Project Practice

- [ ] **Create a Simple HTML Page**
  - Try starting with "Create an HTML page that displays Hello World."

- [ ] **Request Code Explanations**
  - Share existing code and ask "Explain what this code does."
  - Very useful for understanding unfamiliar codebases.

- [ ] **Request Error Fixes**
  - Paste an error message and ask "Fix this error."
  - Claude will analyze the cause and suggest a solution.

---

## Level 2: Intermediate

> For those who have learned the basics and want to boost productivity.

### 2.1 Using CLAUDE.md

- [ ] **Understand the Role of CLAUDE.md**
  - A configuration file at the project root that provides Claude with project context.
  - Record your tech stack, coding conventions, and project structure.

- [ ] **Write a CLAUDE.md for Your Project**
  - Specify your framework, package manager, testing tools, and other details.
  - Example: "This project uses Next.js 14, TypeScript, and pnpm."

- [ ] **Define Coding Conventions**
  - Record naming rules, indentation style, import order, etc. in CLAUDE.md.
  - Claude will follow these rules when generating code.

### 2.2 Writing Effective Prompts

- [ ] **Be Specific**
  - Bad: "Build a login feature"
  - Good: "Create a login form React component that accepts email and password with validation."

- [ ] **Provide Context**
  - Mentioning related files or code first leads to more accurate results.
  - Example: "Refer to src/auth/login.ts and create a signup feature."

- [ ] **Work in Steps**
  - Break large tasks into smaller steps instead of requesting everything at once.
  - Review each step before proceeding to the next.

### 2.3 Using Plan Mode

- [ ] **Understand Plan Mode**
  - A mode where Claude creates a plan before performing complex tasks.
  - It drafts a plan instead of modifying code directly.

- [ ] **Design Features with Plan Mode**
  - For large feature additions, ask "Plan this out first."
  - Review the plan and approve before Claude executes.

- [ ] **Request Plan Revisions**
  - If the plan doesn't look right, ask for changes.
  - Example: "Use SQLite instead of PostgreSQL."

### 2.4 Multi-File Operations

- [ ] **Edit Multiple Files at Once**
  - Request batch changes like "Remove all console.log statements from every component."
  - Claude finds and edits each relevant file.

- [ ] **Request Refactoring**
  - Ask "Split this module into multiple files."
  - Import paths are automatically updated.

- [ ] **Explore Project Structure**
  - Ask "Explain the project folder structure" to quickly understand a new project.
  - Very useful when onboarding to a new codebase.

### 2.5 Testing and Debugging

- [ ] **Request Test Code Generation**
  - Ask "Write unit tests for this function" to auto-generate tests.
  - Tests are written in a consistent style matching existing patterns.

- [ ] **Run and Fix Tests Iteratively**
  - Learn the cycle: "Run the tests" then on failure "Fix the failing tests."
  - Claude analyzes error messages and fixes the code.

- [ ] **Learn the Debugging Workflow**
  - Share error logs and start with "Analyze the root cause."
  - Claude traces through related code to find the root issue.

### 2.6 Advanced Git Integration

- [ ] **Create and Switch Branches**
  - Use natural language: "Create and switch to a feature/login branch."

- [ ] **Create a Pull Request**
  - Ask "Create a PR" and Claude will auto-generate the title and description.
  - Requires GitHub CLI (gh) to be installed.

- [ ] **Request a PR Review**
  - You can ask Claude to review someone else's pull request.
  - "Review the changes in this PR."

---

## Level 3: Advanced

> Master advanced features of Claude Code and maximize team productivity.

### 3.1 Custom Slash Commands

- [ ] **Create Project-Specific Custom Commands**
  - Create markdown files in the `.claude/commands/` folder.
  - Example: `.claude/commands/deploy.md` can be run as `/deploy`.

- [ ] **Set Up Team-Shared Commands**
  - Include shared commands in Git so all team members can use them.
  - Standardize repetitive tasks like code review, deployment, and testing.

- [ ] **Use Variables ($ARGUMENTS) in Commands**
  - Use `$ARGUMENTS` in command templates to pass arguments at runtime.
  - Example: `/review $ARGUMENTS` becomes `/review src/auth/login.ts`

### 3.2 MCP Server Integration

- [ ] **Understand MCP (Model Context Protocol)**
  - A protocol that connects external tools and data sources to Claude Code.
  - Access databases, APIs, file systems, and more.

- [ ] **Configure an MCP Server**
  - Set it up in `.claude/settings.json`.
  - Integrate with PostgreSQL, Slack, Jira, and more.

- [ ] **Build a Custom MCP Server**
  - Develop a dedicated MCP server tailored to your team to extend Claude's capabilities.
  - Connect internal APIs and in-house tools.

### 3.3 Hooks System

- [ ] **Understand Hooks**
  - Shell scripts that respond to specific Claude events (file saves, command execution, etc.).
  - Automate code formatting, linting, and more.

- [ ] **Set Up PreToolUse Hooks**
  - Hooks that run before Claude uses a tool.
  - Automatically block certain actions or validate conditions.

- [ ] **Set Up PostToolUse Hooks**
  - Hooks that run after Claude uses a tool.
  - Use for auto-formatting, lint checks after file edits, etc.

- [ ] **Set Up Notification Hooks**
  - Send notifications when long-running tasks complete.
  - Examples: desktop notifications, sound alerts.

### 3.4 Headless Mode

- [ ] **Run Single Commands from the CLI**
  - Use `claude -p "Find all TODOs in this project"` for one-off queries.
  - Great for scripts and automation pipelines.

- [ ] **Use Pipeline Input**
  - Pipe input like `cat error.log | claude -p "Analyze this error"`.
  - Use for log analysis, automated code review, and more.

- [ ] **Integrate into CI/CD Pipelines**
  - Run Claude Code in GitHub Actions, Jenkins, etc.
  - Automate PR reviews, code quality checks, and documentation generation.

### 3.5 Multi-Agent Workflows

- [ ] **Understand Parallel Agents**
  - Claude Code distributes complex tasks across multiple sub-agents for parallel processing.
  - Exploration, planning, and execution happen simultaneously for faster results.

- [ ] **Use the Worktree Feature**
  - Use Git worktrees so agents work in isolated workspaces.
  - Experiment without affecting the main codebase.

- [ ] **Plan Large-Scale Refactoring**
  - Plan and execute changes spanning dozens of files.
  - Use the iterative cycle: Plan Mode, step-by-step execution, and test verification.

### 3.6 Performance Optimization

- [ ] **Manage the Context Window**
  - Use `/clear` when conversations get long to maintain performance.
  - Provide only the necessary context for better efficiency.

- [ ] **Optimize CLAUDE.md**
  - Remove unnecessary information and keep only essential instructions.
  - Too much content can cause confusion (recommended under 200 lines).

- [ ] **Understand Model Selection Strategy**
  - Use Haiku for simple tasks (fast and affordable), Opus for complex ones (powerful).
  - Switch models with the `/model` command.

### 3.7 Security and Permissions

- [ ] **Configure Permission Modes**
  - Set which tools are auto-allowed and which require confirmation.
  - Fine-tune controls in `.claude/settings.json`.

- [ ] **Protect Sensitive Files**
  - Prevent accidental modification of `.env` files, auth keys, and other sensitive data.
  - Use in combination with `.gitignore`.

- [ ] **Establish Team Security Policies**
  - Create guidelines for safe Claude Code usage across the team.
  - Define standards for which actions can be auto-approved.

### 3.8 Team Collaboration Workflows

- [ ] **Standardize Team CLAUDE.md**
  - Define a consistent CLAUDE.md structure and content for each project.
  - Significantly reduces onboarding time for new team members.

- [ ] **Build Automated Code Review**
  - Set up a workflow where Claude automatically reviews PRs when they are created.
  - Detect coding standard violations, potential bugs, and performance issues.

- [ ] **Build Automated Documentation**
  - Create a process that automatically updates related documentation when code changes.
  - Keep API docs, changelogs, and architecture docs up to date.

---

## Study Tips

1. **Practice a little every day** -- Don't try to learn everything at once; try one or two new things each day.
2. **Apply it to real projects** -- You learn fastest when using it on actual work, not toy projects.
3. **Don't be afraid to fail** -- Git has your back, so you can always roll back. Experiment freely.
4. **Keep a log of good prompts** -- They become your personal playbook.
5. **Leverage the community** -- Check GitHub Issues, forums, and other users' tips for inspiration.

---

## Resources

- [Claude Code Official Docs](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Anthropic Official Blog](https://www.anthropic.com/blog)
