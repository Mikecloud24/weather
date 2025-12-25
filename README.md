# weather (MCP server)

MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems. Using MCP, AI Applications can connect to data sources, tools and workflows to enable them access key informations and perform tasks.

## Why it MCP matter?

There are numerous benefits of using MCP. Here are a few examples:

- Developers: MCP reduces development time and complexity when building, or integrating with, an AI application or agent.

- AI applications or agents: MCP provides access to an ecosystem of data sources, tools and apps which will enhance capabilities and improve the end-user experience.

- End-users: MCP results in more capable AI applications or agents which can access your data and take actions on your behalf when necessary.


## Overview

This repository contains a small .NET MCP-style server project located in the `Tools` directory. 

## Project layout

- `Tools/` - main project source and project file (`weather.csproj`).
- `weather.sln` - solution file.

## Build and run

To build the project:

```powershell
dotnet build Tools/weather.csproj
```

To run the project:

```powershell
dotnet run --project Tools/weather.csproj
```

## Test Results:

- ![alt text](image.png)

- ![alt text](image-1.png)

- ![alt text](image-2.png)

- ![alt text](image-3.png)


## Testing your server with Claude for Desktop

- Make sure you have Claude for Desktop installed and updated to the latest version

- Configure Claude for Desktop for whichever MCP servers you want to use, eg.

- Open your Claude for desktop at: ~/Library/Application Support/Claude/claude_desktop_config.json  in a text editor and create the file if it doesn't exist, if it does... update your server path.

- Use this to open Claude for desktop on windows:

```powershell
code $env:AppData\Claude\claude_desktop_config.json
```

- And add this code or update your server path:

```powershell
{
  "mcpServers": {
    "weather": {
      "command": "dotnet",
      "args": [
        "run",
        "--project",
        "C:\\ABSOLUTE\\PATH\\TO\\PROJECT",
        "--no-build"
      ]
    }
  }
}
```

## This tells Claude for Desktop:

- There’s an MCP server named “weather” 

- Launch it by running dotnet run /ABSOLUTE/PATH/TO/PROJECT Save the file, and restart Claude for Desktop.


## What’s happening under the hood

When you ask a question (Example using Claude for desktop)

- The client sends your question to Claude

- Claude analyzes the available tools and decides which one(s) to use

- The client executes the chosen tool(s) through the MCP server

- The results are sent back to Claude

- Claude formulates a natural language response

- The response is displayed to you!



## For more information, please visit:

- https://modelcontextprotocol.io/docs/develop/build-server#c%23

- https://modelcontextprotocol.io/docs/develop/build-client#c%23

