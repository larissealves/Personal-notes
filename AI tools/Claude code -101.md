Link: https://academy.claude.com/courses/claude-code-101

Claude Code has direct access to your files, your terminal, and your entire codebase. Instead of copying and pasting code back and forth, it goes in and does the work itself.

*What is an Agent?*

An AI Agent is software that can interact with its environment and perform actions to complete a defined goal.

*What Can Claude Code Actually Do?*
- Read and understand your codebase. You can ask Claude Code to explain a feature or trace a bug throughout your code.
- Edit files across your project. Claude Code can refactor a function and update every file that references it.
- Run terminal commands. It can execute your build script, run your tests, install packages, and use the output to decide what to do next.
- Search the web. If it needs documentation or the latest API references, it can look that up for you.

keep these three concepts in mind:
- The context window
- You control its permissions
- It can make mistakes

--

When you open Claude Code in a project with no written instructions, it starts each session knowing little about the project. It has to re-explore your codebase, figure out what dependencies are needed, and understand what features are already implemented.

# The CLAUDE.md file

*CLAUDE.md is for Teams*

You can (and should) commit your CLAUDE.md to version control so your team benefits from it. There's actually a hierarchy of memory files depending on who they're for:

Project-level CLAUDE.md lives in the root directory of your project. Shared with the team.

User-level CLAUDE.md lives in your configuration folder. This one is just for you and applies across all your projects. Put your personal preferences here.

*Recap*

The difference between a frustrating Claude Code session and a productive one often comes down to context — and the CLAUDE.md file is how you provide that context.

# Permission Mode
- Manual mode: Claude asks permission before it edits a file or runs a command, apart from a built-in set of read-only commands like ls and git status.
- Accept edits mode:  File edits and common filesystem commands. are automatically approved, but other commands ask as they do in manual mode 
- Auto mode: Claude works without routine permission prompts while a background safety check screens most actions; when something is blocked, Claude usually finds a safer approach or asks you for the go-ahead.

> There's no right or wrong answer — it's whatever you're comfortable with.

# The explore → plan → code → commit workflow

* Explore and Plan Mode:* In plan mode, Claude can't edit files
Shift + Tab menu is Plan Mode
Plan mode takes your prompt, then reads files and runs shell commands to analyze your codebase and research your suggested implementation, without editing your source files.
Plan mode is great for planning complex changes or doing a safe code review.

> Open the root directory of your project and run claude. Press Shift + Tab until the status bar shows plan mode on, then write a prompt

Let Claude plan it out. After reviewing the plan, if it looks good, accept it and let Claude work through it.

Depending on your permission mode, it may check in with you along the way. At the end

example: https://academy.claude.com/courses/claude-code-101/your-first-prompt

*Code:*  
Once the plan looks good, select one of the "Yes" options to accept it and let Claude work through the list items. The option you pick sets your permission mode. 

* Define success criteria.
* Add tools: ools that help Claude complete its goals remove a lot of back and forth. For example, if you're building web UIs, install the Claude in Chrome extension so Claude Code can control a browser tab and test the UI directly.
* Include a test suite.

*Commit*
Once you've tested the changes yourself and are happy with the results, it's time to push your code. Before you commit, run a subagent code reviewer to look at your work.

*Recap*

To be effective with Claude Code, follow the Explore, Plan, Code, and Commit workflow:


Explore gives Claude the relevant context it needs for your project.
Plan creates a plan of action that Claude uses to measure success.
Code is the back and forth between you and Claude before settling on the final outcome.
Commit helps you review and push your code so you can start on your next feature.

# Context Window
amount of space Claude can hold in its memory. Whenever you enter a prompt, Claude reads a file, runs a tool call, or receives a tool call result, it's all adding to the context window

When you approach the limit, the context window is automatically compacted. Compaction summarizes important details and removes unnecessary tool call results to free up space.

Managing context within Claude Code is crucia

*Command*

/compact: Keeping the context relevant to your current feature is important.
/clear: when you want to start a new feature
/context: check the state of your context

*Tips for Saving Context Space*
- Be specific, Manage your MCP servers
- Use subagents. Subagents run in parallel with your main agent but have a completely separate context window. For tasks where you only need the answer — like "where are the authentication endpoints located?" — a subagent does the work and returns just a summary to your main agent, keeping your primary context clean.

# Code review
The session that wrote the code isn't the best judge of it either. 

So check a change twice before you keep it. Read the diff yourself, then have Claude review it from a clean context, without this session's history.

Start with the diff, which shows the lines removed and added, file by file. Run /diff to see your uncommitted changes

As you read, *look for three things* every time:
Changes you didn't ask for, such as an edited config value or a rewritten helper.
Tests that got weaker because they were skipped, deleted, or loosened until they passed.
New packages and hard-coded values, such as a dependency added for one function or a key written into the code.

*Undo a wrong change* If the whole change is wrong, run /rewind

after this, Ask for a second opinion

/code-review : starts from a clean context, with none of that history. 

The review runs in the background for seconds to a few minutes.

*Decide what to do with each finding*
- Fix now. The problem is real and it matters.
- Ask why. You can't confirm the finding, or it seems off. A reviewer reading the change cold can miss things too.
- Leave it. The problem is real but small, so batch it with others for a later session.

*When to do both checks*
It's too big to hold in your head.
It touches something sensitive or does something destructive.
You're about to hand the work to a teammate.

*Recap*
Read the diff with /diff before you trust the summary.
Get a second opinion from a clean context with /code-review.
Fix, ask why, or leave each finding, and ask for evidence with every fix.

# Subagents
Managing context in Claude Code is important. For things like tool calls exploring your codebase or running web searches for research use a subagents. Claude spawns a subagent to handle a tasks and runs in parallel with its own context window, does all the exploration work, and once finished, summarizes its findings and returns that summary back to Claude.
The result: you get the answer you were looking for, without the entire journey it took to get there cluttering your main context.

*Creating Your Own Subagent*
Subagents are defined in Markdown files with YAML frontmatter. Describe the subagent you want and where to save it:

> Create a code-reviewer subagent in .claude/agents/ that reviews code for bugs and readability. Make it read-only.

Further Customization

Subagents can be customized furthe
- Persistent memory: This is great if you're using it consistently on the same projects.
- Preload skills

*Recap*
Keeping your context window clean is one of the best ways to stay productive with Claude Code. With subagents, you can run an agent in the background to handle the heavy lifting and return just the answer to your main context window.

# MCP - Model Context Protocol 
MCP connects Claude Code to your external tools and data sources.
When you ask a question, Claude automatically understands when it should use those tools to better handle your query. Add servers with claude mcp add. Scope them to your project with .mcp.json so your team gets them automatically. And keep an eye on context usage by disabling servers you're not actively using.

ools give agents like Claude Code the ability to perform actions that help them complete tasks more effectively.

# HOOKS

Hooks let you run commands at specific points in Claude Code's lifecycle. 
Common use cases include:
- Auto-formatting after file edits
- Logging all executed commands for compliance
- Blocking dangerous operations like modifying production files
- Sending yourself notifications when Claude finishes a task

Hooks are configured in your ``settings.json``.
PreToolUse — runs before a tool call
PostToolUse — runs after a tool call completes
UserPromptSubmit — runs when you submit a prompt, before Claude processes it
Stop — runs when Claude finishes responding
Notification — runs when Claude sends a notification

*Recap*

Hooks give you deterministic control over Claude Code's behavior. Use PostToolUse for auto-formatting and logging. Use PreToolUse to block dangerous operations. Configure them in settings.json and view them with /hooks. And check them into your repo so your team gets them too.


If something needs to happen every time without fail, don't put it in a prompt. Put it in a hook.