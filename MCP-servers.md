* Model Context Protocol - standard for AI models to interact with external sources
* MCP servers follow this protocol to expose tools and resources to a model
* Claude interacts with MCP server, MCP server communicates with the external source and then communicates response with Claude
* Install in claude code using local server or remote server connection
* MCP scope:
   * local scope
      * default
      * setup config lives in `.claude.json`
      * good for sensitive information
   * project scope
      * setup config gets added directly to .mcp.json within project
      * good for sharing with teams
   * user scope
      * setup config is available for all projects
      * good for common personal utilities
* `mcp` command
   * lists mcp servers
   * update mcp server settings/avaliable tools
* Add instructions to CLAUDE.md for using any new MCP server