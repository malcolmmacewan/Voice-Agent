# ELMO - Meeting Facilitation Agent

**E**nough, **L**et's **M**ove **O**n - An AI-powered meeting facilitator that helps keep conversations productive.

## Overview

ELMO is a voice agent that can be dialed into meetings (via Teams or any phone-based meeting platform) to actively listen and intervene when conversations become circular, redundant, or stalled. It uses OpenAI's GPT-4 Realtime API to understand conversation patterns and diplomatically suggest moving forward when appropriate.

## How It Works

1. **Join a Meeting**: Dial the Twilio number associated with ELMO from within your Teams call (or conference in the number)
2. **ELMO Listens**: The agent introduces itself briefly then listens silently to the meeting
3. **Intervention When Needed**: ELMO speaks up when it detects:
   - Circular discussions (same points repeated without new information)
   - Conversation lulls (awkward silences or stalled discussion)
   - Redundancy (multiple people restating the same ideas)
   - Topic drift (extended off-topic discussion)
   - Unproductive debate (arguments stuck without progress)
4. **Meeting Summary**: After the call, ELMO generates a summary with key topics, action items, and intervention count

## ELMO's Behavior

### Intervention Triggers
- Circular discussions
- Long pauses or lulls
- Redundant points being repeated
- Off-topic drift
- Unproductive arguments

### Communication Style
- Respectful and diplomatic
- Brief interventions (1-2 sentences)
- Acknowledges what's been covered
- Suggests moving forward
- Proposes next topics when appropriate

### Example Interventions
- "I think we've covered this well - shall we capture this decision and move to the next item?"
- "Let's capture these points and move forward. What's our next topic?"
- "I'm sensing we might be ready for the next discussion point."

## Setup

### Prerequisites
- Python 3.8+
- Twilio account with phone number
- OpenAI API key (with access to GPT-4 Realtime API)
- N8N instance or webhook endpoint (optional, for meeting summaries)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Voice-Agent
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure environment variables (create a `.env` file):
```env
OPENAI_API_KEY=your_openai_api_key
TWILIO_SID=your_twilio_account_sid
TWILIO_TOKEN=your_twilio_auth_token
N8N_WEBHOOK_URL=your_n8n_webhook_url
PORT=5024
VOICE=sage
MAX_CALL_DURATION=1800
```

4. Configure Twilio:
   - Set your Twilio phone number's webhook to: `https://your-domain.com/incoming-call`
   - Ensure your server is publicly accessible (use ngrok for testing)

5. Run the server:
```bash
python server.py
```

## Usage

### Inviting ELMO to a Meeting

#### From Microsoft Teams:
1. Join your Teams meeting
2. Click "Show participants"
3. Click "Invite someone" or "Add people"
4. Enter the ELMO Twilio phone number
5. ELMO will join and introduce itself

#### From Any Phone-Based Meeting:
1. Join your meeting normally
2. Use your meeting platform's "Add caller" or "Invite by phone" feature
3. Dial the ELMO Twilio number
4. ELMO will join and introduce itself

### During the Meeting

ELMO will:
- Remain silent during productive conversation
- Intervene diplomatically when patterns are detected
- Help move conversations forward without being pushy
- Track the overall flow and topics

### After the Meeting

If configured, ELMO will send a summary to your N8N webhook containing:
- Meeting summary
- Key topics discussed
- Number of ELMO interventions
- Action items identified
- Meeting duration

## Configuration Options

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `OPENAI_API_KEY` | Required | Your OpenAI API key |
| `TWILIO_SID` | Required | Twilio Account SID |
| `TWILIO_TOKEN` | Required | Twilio Auth Token |
| `N8N_WEBHOOK_URL` | Required | Webhook URL for meeting summaries |
| `PORT` | 5024 | Server port |
| `VOICE` | sage | OpenAI voice (alloy, echo, fable, onyx, nova, shimmer, sage) |
| `MAX_CALL_DURATION` | 300 | Maximum call duration in seconds (default 5 min) |

## API Endpoints

### `GET /`
Health check endpoint
```json
{
  "message": "ELMO - Meeting Facilitation Agent",
  "version": "1.0.0",
  "status": "operational"
}
```

### `POST /incoming-call`
Twilio webhook endpoint for incoming calls (configured in Twilio dashboard)

### `WebSocket /media-stream`
WebSocket endpoint for Twilio media streaming (used automatically)

### `GET /health`
Detailed health check with session information
```json
{
  "status": "healthy",
  "active_sessions": 0,
  "n8n_configured": true,
  "uptime": 1234567890,
  "version": "1.0.0"
}
```

## Architecture

```
Teams Meeting → Phone Dial → Twilio Number
                                  ↓
                          /incoming-call endpoint
                                  ↓
                          TwiML Response
                                  ↓
                     WebSocket /media-stream
                                  ↓
                    ┌──────────────────────┐
                    │   ELMO Agent         │
                    │  - Session mgmt      │
                    │  - Audio streaming   │
                    │  - Pattern detection │
                    └──────────────────────┘
                                  ↓
                    OpenAI Realtime API
                    (GPT-4 Realtime)
                                  ↓
                    Voice responses back
                                  ↓
                          Twilio → Meeting
```

## Technical Details

- **Framework**: FastAPI with WebSocket support
- **Telephony**: Twilio Media Streams (G.711 ulaw codec)
- **AI Model**: GPT-4 Realtime API (gpt-4o-realtime-preview-2024-10-01)
- **Transcription**: Whisper-1
- **Voice Activity Detection**: Server-side VAD (enables natural interruptions)
- **Summary Generation**: GPT-4o-mini

## Limitations

- ELMO hears the meeting as a single audio stream (can't distinguish individual speakers)
- Audio quality depends on the phone connection used to dial in
- Someone must manually dial ELMO into the meeting (it can't join autonomously)
- Default max call duration is 5 minutes (configurable via `MAX_CALL_DURATION`)

## Customization

### Adjusting ELMO's Behavior

Edit the `SYSTEM_MESSAGE` in [server.py](server.py) (lines 33-61) to:
- Change intervention triggers
- Adjust communication style
- Modify greeting behavior
- Add specific domain knowledge

### Changing the Voice

Set the `VOICE` environment variable to one of:
- `alloy` (neutral)
- `echo` (male)
- `fable` (British accent)
- `onyx` (deep male)
- `nova` (female)
- `shimmer` (soft female)
- `sage` (default, balanced)

### Extending Call Duration

Increase `MAX_CALL_DURATION` in your `.env` file:
```env
MAX_CALL_DURATION=3600  # 1 hour
```

## Troubleshooting

### ELMO isn't responding
- Check Twilio webhook configuration
- Verify OpenAI API key is valid
- Check server logs for errors
- Ensure server is publicly accessible

### Audio quality issues
- Check phone/Teams connection quality
- Verify Twilio account has good connectivity
- Consider using a better quality calling method

### ELMO interrupts too much/too little
- Adjust the `temperature` setting in [server.py:468](server.py#L468) (higher = more spontaneous, lower = more conservative)
- Modify the `SYSTEM_MESSAGE` to change intervention thresholds
- Current temperature: 0.4 (conservative)

## Development

### Running locally with ngrok
```bash
# Start ngrok
ngrok http 5024

# Update Twilio webhook to ngrok URL
# Then start the server
python server.py
```

### Testing
Test the `/health` endpoint to verify the server is running:
```bash
curl http://localhost:5024/health
```

## License

MIT License

## Support

For issues or questions, please open an issue in the repository.
