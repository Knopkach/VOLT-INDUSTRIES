
$tools = @'
# VOLT INDUSTRIES — TOOL CATALOG

All tools must be checked for current free-tier availability.

| Tool | Purpose | Cost Policy |
|---|---|---|
| ChatGPT | Coordination and analysis | Free tier |
| Gemini | Research and analysis | Free tier |
| Claude | Independent review | Free tier if available |
| GitHub Copilot | Coding assistance | Free tier if available |
| GitHub | Source control | Free tier |
| Git | Version control | Free |
| Roblox Studio | Game development | Free |
| Blender | 3D production | Free |
| Krita | 2D production | Free |
| Audacity | Audio editing | Free |
| Notion | Documentation | Free tier |
| Metricool | Social analytics | Free tier if available |
| DaVinci Resolve | Video editing | Free version |

## TOOL ADOPTION RULES

1. Verify availability before use.
2. Check usage limits.
3. Check licensing and commercial usage rights.
4. Identify privacy implications.
5. Find a free alternative.
6. No paid subscription without founder approval.

## IMPORTANT

A free tool does not automatically grant
commercial rights to every generated asset.

Check each service's terms and asset licenses.
'@

Set-Content "10_AI_AGENTS\08_TOOL_CATALOG\TOOLS.md" $tools -Encoding UTF8

Write-Host "TOOL CATALOG CREATED"
