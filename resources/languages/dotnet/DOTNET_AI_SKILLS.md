# AI Agents & Microsoft .NET Skills

![Image](../../images/dotnet_skills.jfif)

Microsoft published an open-source repository (dotnet/skills) with **99 skills** and 14 plugins for AI Agents (GitHub Copilot, Cursor, Claude Code, etc.).

A **skill** is a folder with instructions that the AI agent loads only when it needs them. You write the steps once and the AI follows them every time.

### The 5 Essential Plugins
1. **dotnet-upgrade**: Migrates projects to newer versions (.NET 8 to 10) and enables *nullable reference types*.
2. **dotnet-data**: Contains the optimizing-ef-core-queries skill, which detects N+1 queries, chooses the correct tracking mode, and removes EF Core performance pitfalls.
3. **dotnet-aspnet**: Helps build Web API endpoints and file upload in Minimal APIs the right way.
4. **dotnet-test**: The largest plugin, with 22 skills to run tests, filter, and switch between test frameworks.
5. **dotnet-ai**: For building, debugging, and testing MCP servers (Model Context Protocol) with the C# SDK.

### Best Practices
- **Do not install all 99 skills**: Each skill adds its description to the agent's context. Install only the plugins that match your stack.
- **Create your own skills**: Microsoft's skills know .NET, but they do not know *your* project's rules (e.g., "we don't use repositories", "entities have X properties"). Create custom skills for your style.
- **Be explicit in the prompt**: Instead of letting the agent guess, say which skill you want to use (e.g., "use the query optimization skill").
