# Airthings Consumer MCP Server

[![npm](https://badgen.net/npm/v/airthings-consumer-mcp)](https://www.npmjs.com/package/airthings-consumer-mcp)
[![node](https://badgen.net/npm/node/airthings-consumer-mcp)](https://www.npmjs.com/package/airthings-consumer-mcp)
[![downloads](https://badgen.net/npm/dt/airthings-consumer-mcp)](https://www.npmjs.com/package/airthings-consumer-mcp)

A Model Context Protocol (MCP) server for Airthings Air Quality Monitor devices.

## Claude Desktop

Download airthings-consumer-mcp.mcpb from [Releases](https://github.com/michaelahern/airthings-consumer-mcp/releases)

### Installation

 * [Getting Started with Local MCP Servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop)
 * [Desktop Extensions: One-click MCP server installation for Claude Desktop](https://www.anthropic.com/engineering/desktop-extensions)

### Screenshot

![Screenshot of Claude Desktop showing a sample interaction with Airthings Consumer MCP Server](./claude.png)

## Claude Code

Config: [`.mcp.json`](.mcp.json)

```text
$ claude
╭───────────────────────────────────────────────────╮
│ ✻ Welcome to Claude Code!                         │
│                                                   │
│   /help for help, /status for your current setup  │
│                                                   │
│   cwd: /workspaces/airthings-consumer-mcp         │
╰───────────────────────────────────────────────────╯

> Use #airthings to get the current indoor air quality and provide an opinion on the current readings.

● Kitchen Air Quality - Very Good

  Excellent readings:
  - Radon: 0.89 pCi/L (well below EPA action level)
  - CO2: 465 ppm (good ventilation)
  - Temperature: 69.6°F (comfortable)
  - VOCs: 114 ppb (improved from earlier, good level)

  Good readings:
  - PM2.5/PM1: 2 mg/m³ (low particulate matter)

  Needs attention:
  - Humidity: 34% (still low - add moisture to reach 40-60%)

  Bedroom device appears offline or not reporting data.
```

## Amazon Kiro

Config: [`.kiro/settings/mcp.json`](.kiro/settings/mcp.json)

```text
$ kiro-cli
                            
          ⣀⣤⣤⣶⣶⣤⣤⣄⡀         
        ⢠⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣶⣄       
        ⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡄      
       ⢸⣿⣿⣿⣿⣿⣿⠁⢹⣿⠁⢹⣿⣿⣧        Welcome to Kiro CLI V3
       ⢸⣿⣿⣿⣿⣿⣿⣄⣼⣿⣄⣼⣿⣿⣿        Learn more: https://kiro.dev/docs/cli/v3/
       ⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿         
      ⢰⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿        kiro-cli --v2   Launch the previous experience instead
      ⢿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠃      
        ⠸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⠁       
         ⠙⠛⠛⠛⠋⠁⠙⠛⠛⠉         
                            

  Use #airthings to get the current indoor air quality and provide an opinion on the current readings.                                                                                                                                                                                                                                                              
 
▸ 1 MCP call · 1 other call

• Kitchen air quality is good overall. A few readings are worth watching.
  
  Kitchen (View Plus)
  - CO2, 437 ppm: Excellent. Ventilation is good, and outdoor air is around 420 ppm.
  - VOC, 134 ppb: Good. Airthings treats under 250 ppb as good.
  - PM1 and PM2.5, 0: Excellent. There are no detectable particles. The unit shows as "mgpc", which is probably a labeling quirk. It should be µg/m³.
  - Radon, 2.7 pCi/L (short-term average): Moderate. This is below the EPA action level of 4 pCi/L. It is right at the WHO reference level of 2.7 pCi/L (100 Bq/m³). A short-term average swings a lot, so look at the long-term average before deciding anything. If the long-term figure stays near or above 2.7, consider mitigation or better ventilation, especially in a lived-in space.
  - Humidity, 34%: A bit dry. The comfortable range is 40–60%. This is common in winter and can cause dry skin and static. A humidifier would help.
  - Temperature, 61.1°F: Cool. That is fine if it's intentional or the room is unoccupied.
  - Pressure, 78,478 Pa (about 785 hPa): This is much lower than sea-level pressure (about 1013 hPa). It's normal at roughly 2,000 m (6,500 ft) elevation. If you don't live at that altitude, check the device.
  
  The air is clean in terms of CO2, VOCs and particles. The radon level and the dry air are the two things I'd keep an eye on.
```
