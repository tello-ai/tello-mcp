# Tello Voice MCP Server (`tello-mcp`)

Give **Claude, ChatGPT, Cursor, Claude Code, and any MCP-compatible AI agent** real phone calling capabilities with Korean 070 numbers, domestic SIP telephony, multi-agent voice crews, and call summaries.

**Official Remote MCP Endpoint:** `https://mcp.telloai.io/api/mcp`  
**Platform:** [https://telloai.io](https://telloai.io) · **Docs:** [https://docs.telloai.io/developer/mcp](https://docs.telloai.io/developer/mcp) · **Blog:** [https://blog.telloai.io](https://blog.telloai.io)

> **한국어 요약**: Tello Voice 공식 원격 MCP 서버를 연결하면 Claude·GPT·Cursor 등 AI 에이전트가 실제 한국 070 전화번호로 전화를 걸고(`telephony_call`), 진행 상태를 추적(`telephony_status`), 통화 전사·요약을 받아오며(`telephony_get_summary`), 목표 한 줄로 보이스 에이전트 흐름(크루)을 생성(`telephony_create_crew`)할 수 있습니다. OAuth 2.0과 API 키 인증을 모두 지원합니다.

---

## Key Capabilities
- **Real Korean 070 & SIP Phone Calling**: Place live outbound phone calls directly from your AI assistant without wrestling with overseas telephony workarounds.
- **Zero-Install Remote MCP (`Streamable HTTP`)**: Hosted at `https://mcp.telloai.io/api/mcp` with **OAuth 2.0** interactive sign-in or **Bearer API Key**.
- **Safe Scenario Confirmation**: Outbound calls support draft confirmation (`confirmation_token` + `confirm=true`) and natural-language revisions before dialing.
- **Korean Voice & Business Data Ready**: Handles Korean numbers, dates, addresses, ARS/IVR navigation (`ivr_goal`), human warm transfers, and structured call summaries.
- **Full Agent & Crew Management**: Create multi-agent voice crews from a single goal prompt (`telephony_create_crew`) and manage voice agents & tools directly via MCP.

---

## Quick Start

### 1. Claude Code (CLI One-Liner)
```bash
claude mcp add --transport http tello https://mcp.telloai.io/api/mcp
```
Authenticate via OAuth 2.0 when prompted, or pass an API key header:
```bash
claude mcp add --transport http tello https://mcp.telloai.io/api/mcp \
  --header "Authorization: Bearer <YOUR_TELLO_API_KEY>"
```

### 2. Claude Desktop / Cursor / Windsurf (`mcp.json` or `claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "tello": {
      "url": "https://mcp.telloai.io/api/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TELLO_API_KEY>"
      }
    }
  }
}
```
> **OAuth 2.0 Clients**: Simply add `https://mcp.telloai.io/api/mcp` as a remote MCP server URL—your client will open the Tello sign-in page automatically.  
> **API Keys**: Issue a server key at [https://telloai.io](https://telloai.io) → **개발자 연동 › 서버용 키**.

---

## Available MCP Tools (14)

| Tool | Category | Description |
|---|---|---|
| `telephony_list_agents` | Calls | List available voice agents and multi-agent crews (`agent_id` / `crew_id`) |
| `telephony_call` | Calls | Place a real outbound phone call with prompt, opening message, IVR goal, variables, and optional scenario confirmation |
| `telephony_status` | Calls | Check live call status (`dialing`, `inProgress`, `transferring`, `completed`, `noAnswer`, `failed`, `cancelled`) |
| `telephony_get_summary` | Calls | Fetch completed call transcript, summary, and structured errand answer |
| `list_calls` | Calls | List recent calls with status/agent/date filters |
| `telephony_end_call` | Calls | Immediately hang up an active call |
| `telephony_create_crew` | Crews | Generate, deploy, and publish a multi-agent voice workflow from a single goal description |
| `get_agent` | Agents | Inspect voice agent configuration |
| `create_agent` | Agents | Create a new AI voice agent |
| `update_agent` | Agents | Update voice agent instructions, voice, or settings |
| `list_tools` | Tools | List configured mid-call webhook/business tools |
| `get_tool` | Tools | Inspect a tool definition |
| `create_tool` | Tools | Register a new tool usable during live phone calls |
| `update_tool` | Tools | Update an existing call tool |

---

## Example Prompts in Claude / Cursor
- *"Call `010-1234-5678` using my default Tello agent to confirm tomorrow's 3 PM appointment for Hong Gil-dong and summarize the response."*
- *"Check the status of call `c_726` and give me the full transcript summary."*
- *"Create a Tello voice crew that handles clinic appointment confirmations, handles rescheduling, and transfers urgent medical questions to staff."*

---

## Deep-Dive Resources
- **Official MCP Docs**: [https://docs.telloai.io/developer/mcp](https://docs.telloai.io/developer/mcp)
- **Live Korean Voice Latency Dashboard**: [https://telloai.io/latency](https://telloai.io/latency)
- **Pricing**: [https://telloai.io/pricing](https://telloai.io/pricing)
- **Technical Blog**:
  - [How `telephony_call` MCP Tool Works](https://blog.telloai.io/telephony-call-mcp-tool/)
  - [Kakao PlayMCP × Tello MCP Integration](https://blog.telloai.io/kakao-playmcp-tello-mcp/)
  - [Korean SIP / 070 Integration for AI Voice Agents](https://blog.telloai.io/korea-sip-voice-agent-integration/)
  - [Warm Transfer Design for Voice Agents](https://blog.telloai.io/voice-agent-warm-transfer/)
- **Other SDKs & CLI**: [tello-cli](https://github.com/tello-ai/tello-cli) · [tello-python](https://github.com/tello-ai/tello-python) · [tello-js](https://github.com/tello-ai/tello-js) · [tello-go](https://github.com/tello-ai/tello-go) · [tello-java](https://github.com/tello-ai/tello-java) · [tello-rust](https://github.com/tello-ai/tello-rust)

## License
Documentation and configuration templates in this repository are MIT licensed. Hosted MCP service usage is governed by Tello Voice Terms of Service at [https://telloai.io](https://telloai.io).
