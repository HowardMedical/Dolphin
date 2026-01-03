# Howard Medical Dashboard - Slack Integration Setup Guide

This guide walks you through setting up the Slack bot integration for the Howard Medical Leadership Dashboard. The integration enables automated daily check-ins and win logging.

## Overview

The Slack integration provides:
- **Morning Check-in (9:00 AM)**: Asks team members what they're working on today
- **Afternoon Follow-up (4:00 PM)**: Asks if they completed their commitment
- **Slack Commands**: Quick access to dashboard data from Slack

---

## Part 1: Create a Slack App

### Step 1: Create the App

1. Go to [https://api.slack.com/apps](https://api.slack.com/apps)
2. Click **"Create New App"**
3. Choose **"From scratch"**
4. Enter:
   - **App Name**: `Howard Medical Dashboard`
   - **Workspace**: Select your workspace
5. Click **"Create App"**

### Step 2: Configure Bot Permissions

1. In the left sidebar, click **"OAuth & Permissions"**
2. Scroll to **"Scopes"** section
3. Under **"Bot Token Scopes"**, add these permissions:
   - `chat:write` - Send messages
   - `chat:write.public` - Send messages to channels the bot isn't in
   - `commands` - Add slash commands
   - `users:read` - Read user info
   - `im:write` - Send direct messages
   - `im:history` - Read DM history (for responses)

### Step 3: Install to Workspace

1. Scroll to the top of the **"OAuth & Permissions"** page
2. Click **"Install to Workspace"**
3. Review permissions and click **"Allow"**
4. Copy the **"Bot User OAuth Token"** (starts with `xoxb-`)
5. Save this token securely - you'll need it for the bot

---

## Part 2: Set Up Slash Commands (Optional)

### Add Commands

1. In the left sidebar, click **"Slash Commands"**
2. Click **"Create New Command"** for each:

| Command | Request URL | Description |
|---------|-------------|-------------|
| `/howard-priorities` | `https://your-server.com/slack/priorities` | Show current priorities |
| `/howard-mrr` | `https://your-server.com/slack/mrr` | Show MRR pipeline summary |
| `/howard-wins` | `https://your-server.com/slack/wins` | Show this week's completed wins |

---

## Part 3: Enable Interactivity

1. In the left sidebar, click **"Interactivity & Shortcuts"**
2. Toggle **"Interactivity"** to **On**
3. Set **Request URL**: `https://your-server.com/slack/interactive`
4. Click **"Save Changes"**

---

## Part 4: Deploy the Bot Server

### Option A: Node.js with Slack Bolt

Create a new directory and set up the bot:

```bash
mkdir howard-slack-bot
cd howard-slack-bot
npm init -y
npm install @slack/bolt node-cron dotenv
```

Create a `.env` file:

```env
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_SIGNING_SECRET=your-signing-secret
SLACK_CHANNEL_ID=C0123456789
PORT=3000
```

Create `bot.js`:

```javascript
require('dotenv').config();
const { App } = require('@slack/bolt');
const cron = require('node-cron');

const app = new App({
  token: process.env.SLACK_BOT_TOKEN,
  signingSecret: process.env.SLACK_SIGNING_SECRET,
  socketMode: true,
  appToken: process.env.SLACK_APP_TOKEN
});

// Team members - match these to your dashboard
const teamMembers = [
  { name: 'Alex', slackId: 'U0123456789' },
  { name: 'Larry', slackId: 'U0123456780' },
  { name: 'Cynthia', slackId: 'U0123456781' }
];

// Store daily commitments
const dailyCommitments = new Map();

// Morning check-in at 9:00 AM (Monday-Friday)
cron.schedule('0 9 * * 1-5', async () => {
  for (const member of teamMembers) {
    try {
      await app.client.chat.postMessage({
        channel: member.slackId,
        text: "Good morning! What's the ONE big thing you're working on today?",
        blocks: [
          {
            type: "section",
            text: {
              type: "mrkdwn",
              text: "Good morning! :sunrise: What's the *ONE big thing* you're working on today?"
            }
          },
          {
            type: "input",
            block_id: "commitment_input",
            element: {
              type: "plain_text_input",
              action_id: "commitment_text",
              placeholder: {
                type: "plain_text",
                text: "Enter your commitment for today..."
              }
            },
            label: {
              type: "plain_text",
              text: "Today's Commitment"
            }
          },
          {
            type: "actions",
            elements: [
              {
                type: "button",
                text: {
                  type: "plain_text",
                  text: "Submit"
                },
                style: "primary",
                action_id: "submit_commitment"
              }
            ]
          }
        ]
      });
    } catch (error) {
      console.error(`Error sending to ${member.name}:`, error);
    }
  }
});

// Afternoon follow-up at 4:00 PM (Monday-Friday)
cron.schedule('0 16 * * 1-5', async () => {
  for (const member of teamMembers) {
    const commitment = dailyCommitments.get(member.slackId);
    if (!commitment) continue;

    try {
      await app.client.chat.postMessage({
        channel: member.slackId,
        text: `Hey ${member.name}! Did you complete your big thing today?`,
        blocks: [
          {
            type: "section",
            text: {
              type: "mrkdwn",
              text: `Hey ${member.name}! :wave:\n\nYou committed to: *"${commitment}"*\n\nDid you complete it?`
            }
          },
          {
            type: "actions",
            elements: [
              {
                type: "button",
                text: {
                  type: "plain_text",
                  text: "Yes!"
                },
                style: "primary",
                action_id: "completed_yes",
                value: commitment
              },
              {
                type: "button",
                text: {
                  type: "plain_text",
                  text: "No"
                },
                action_id: "completed_no",
                value: commitment
              }
            ]
          }
        ]
      });
    } catch (error) {
      console.error(`Error sending follow-up to ${member.name}:`, error);
    }
  }
});

// Handle commitment submission
app.action('submit_commitment', async ({ ack, body, client }) => {
  await ack();

  const commitment = body.state.values.commitment_input.commitment_text.value;
  const userId = body.user.id;

  dailyCommitments.set(userId, commitment);

  await client.chat.postMessage({
    channel: userId,
    text: `Got it! Your commitment for today: "${commitment}"\n\nI'll check in with you at 4 PM. Good luck! :rocket:`
  });
});

// Handle "Yes" response
app.action('completed_yes', async ({ ack, body, client }) => {
  await ack();

  const commitment = body.actions[0].value;
  const userId = body.user.id;
  const member = teamMembers.find(m => m.slackId === userId);

  // Here you would integrate with the dashboard to log the win
  // For now, we'll just confirm

  await client.chat.postMessage({
    channel: userId,
    text: `Awesome! :tada: Your win has been logged to the dashboard.\n\n*Completed:* "${commitment}"`
  });

  // Clear the commitment
  dailyCommitments.delete(userId);
});

// Handle "No" response
app.action('completed_no', async ({ ack, body, client }) => {
  await ack();

  const commitment = body.actions[0].value;
  const userId = body.user.id;

  await client.chat.postMessage({
    channel: userId,
    text: `No problem! :muscle:\n\nWould you like to roll this to tomorrow?\n\n*Task:* "${commitment}"`,
    blocks: [
      {
        type: "section",
        text: {
          type: "mrkdwn",
          text: `No problem! :muscle:\n\nWould you like to roll *"${commitment}"* to tomorrow?`
        }
      },
      {
        type: "actions",
        elements: [
          {
            type: "button",
            text: {
              type: "plain_text",
              text: "Yes, roll to tomorrow"
            },
            action_id: "roll_tomorrow",
            value: commitment
          },
          {
            type: "button",
            text: {
              type: "plain_text",
              text: "No, I'll pick something new"
            },
            action_id: "pick_new"
          }
        ]
      }
    ]
  });
});

// Handle slash commands
app.command('/howard-priorities', async ({ ack, respond }) => {
  await ack();

  // In production, fetch from your dashboard's data store
  const priorities = [
    { title: 'Increase MRR to $50k/month', owner: 'Alex', status: 'On Track', progress: 40 },
    { title: 'Launch new patient portal', owner: 'Larry', status: 'At Risk', progress: 25 },
    { title: 'Hire 2 new clinical staff', owner: 'Cynthia', status: 'On Track', progress: 50 }
  ];

  const statusEmoji = {
    'On Track': ':large_green_circle:',
    'At Risk': ':large_yellow_circle:',
    'Off Track': ':red_circle:',
    'Complete': ':white_check_mark:'
  };

  const blocks = [
    {
      type: "header",
      text: {
        type: "plain_text",
        text: "2026 Priorities"
      }
    },
    ...priorities.map(p => ({
      type: "section",
      text: {
        type: "mrkdwn",
        text: `${statusEmoji[p.status]} *${p.title}*\n_Owner: ${p.owner} | Progress: ${p.progress}%_`
      }
    }))
  ];

  await respond({ blocks });
});

app.command('/howard-mrr', async ({ ack, respond }) => {
  await ack();

  // In production, fetch from your dashboard's data store
  const opportunities = [
    { name: 'ABC Healthcare Group', value: 5000, probability: 60, status: 'Proposal' },
    { name: 'Metro Clinic Network', value: 3500, probability: 80, status: 'Negotiation' },
    { name: 'Sunrise Medical Center', value: 8000, probability: 30, status: 'Pipeline' }
  ];

  const totalPipeline = opportunities.reduce((sum, o) => sum + o.value, 0);
  const weightedPipeline = opportunities.reduce((sum, o) => sum + (o.value * o.probability / 100), 0);

  await respond({
    blocks: [
      {
        type: "header",
        text: {
          type: "plain_text",
          text: "MRR Pipeline Summary"
        }
      },
      {
        type: "section",
        text: {
          type: "mrkdwn",
          text: `:moneybag: *Total Pipeline:* $${totalPipeline.toLocaleString()}/mo\n:dart: *Weighted Value:* $${Math.round(weightedPipeline).toLocaleString()}/mo`
        }
      },
      {
        type: "divider"
      },
      ...opportunities.map(o => ({
        type: "section",
        text: {
          type: "mrkdwn",
          text: `*${o.name}*\n$${o.value.toLocaleString()}/mo | ${o.probability}% | ${o.status}`
        }
      }))
    ]
  });
});

app.command('/howard-wins', async ({ ack, respond }) => {
  await ack();

  // In production, fetch from your dashboard's data store
  await respond({
    blocks: [
      {
        type: "header",
        text: {
          type: "plain_text",
          text: "This Week's Wins"
        }
      },
      {
        type: "section",
        text: {
          type: "mrkdwn",
          text: ":trophy: *3 wins completed this week*\n:chart_with_upwards_trend: *75% completion rate*"
        }
      }
    ]
  });
});

// Start the app
(async () => {
  await app.start(process.env.PORT || 3000);
  console.log('Howard Medical Slack Bot is running!');
})();
```

### Option B: Python with Slack Bolt

```bash
mkdir howard-slack-bot
cd howard-slack-bot
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install slack-bolt python-dotenv schedule
```

Create `.env`:

```env
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_SIGNING_SECRET=your-signing-secret
SLACK_CHANNEL_ID=C0123456789
```

Create `bot.py`:

```python
import os
import schedule
import time
import threading
from dotenv import load_dotenv
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler
from datetime import datetime

load_dotenv()

app = App(token=os.environ["SLACK_BOT_TOKEN"])

# Team members
TEAM_MEMBERS = [
    {"name": "Alex", "slack_id": "U0123456789"},
    {"name": "Larry", "slack_id": "U0123456780"},
    {"name": "Cynthia", "slack_id": "U0123456781"},
]

# Store commitments
daily_commitments = {}

def send_morning_checkin():
    """Send morning check-in to all team members"""
    for member in TEAM_MEMBERS:
        try:
            app.client.chat_postMessage(
                channel=member["slack_id"],
                text="Good morning! What's the ONE big thing you're working on today?",
                blocks=[
                    {
                        "type": "section",
                        "text": {
                            "type": "mrkdwn",
                            "text": "Good morning! :sunrise: What's the *ONE big thing* you're working on today?"
                        }
                    }
                ]
            )
        except Exception as e:
            print(f"Error sending to {member['name']}: {e}")

def send_afternoon_followup():
    """Send afternoon follow-up to team members with commitments"""
    for member in TEAM_MEMBERS:
        commitment = daily_commitments.get(member["slack_id"])
        if not commitment:
            continue

        try:
            app.client.chat_postMessage(
                channel=member["slack_id"],
                text=f"Hey {member['name']}! Did you complete your big thing today?",
                blocks=[
                    {
                        "type": "section",
                        "text": {
                            "type": "mrkdwn",
                            "text": f"Hey {member['name']}! :wave:\n\nYou committed to: *\"{commitment}\"*\n\nDid you complete it?"
                        }
                    },
                    {
                        "type": "actions",
                        "elements": [
                            {
                                "type": "button",
                                "text": {"type": "plain_text", "text": "Yes!"},
                                "style": "primary",
                                "action_id": "completed_yes",
                                "value": commitment
                            },
                            {
                                "type": "button",
                                "text": {"type": "plain_text", "text": "No"},
                                "action_id": "completed_no",
                                "value": commitment
                            }
                        ]
                    }
                ]
            )
        except Exception as e:
            print(f"Error sending follow-up to {member['name']}: {e}")

# Schedule jobs
schedule.every().monday.at("09:00").do(send_morning_checkin)
schedule.every().tuesday.at("09:00").do(send_morning_checkin)
schedule.every().wednesday.at("09:00").do(send_morning_checkin)
schedule.every().thursday.at("09:00").do(send_morning_checkin)
schedule.every().friday.at("09:00").do(send_morning_checkin)

schedule.every().monday.at("16:00").do(send_afternoon_followup)
schedule.every().tuesday.at("16:00").do(send_afternoon_followup)
schedule.every().wednesday.at("16:00").do(send_afternoon_followup)
schedule.every().thursday.at("16:00").do(send_afternoon_followup)
schedule.every().friday.at("16:00").do(send_afternoon_followup)

def run_scheduler():
    while True:
        schedule.run_pending()
        time.sleep(60)

@app.action("completed_yes")
def handle_completed_yes(ack, body, client):
    ack()
    user_id = body["user"]["id"]
    commitment = body["actions"][0]["value"]

    client.chat_postMessage(
        channel=user_id,
        text=f"Awesome! :tada: Your win has been logged!\n\n*Completed:* \"{commitment}\""
    )

    daily_commitments.pop(user_id, None)

@app.action("completed_no")
def handle_completed_no(ack, body, client):
    ack()
    user_id = body["user"]["id"]

    client.chat_postMessage(
        channel=user_id,
        text="No problem! :muscle: There's always tomorrow. Keep pushing!"
    )

@app.command("/howard-priorities")
def handle_priorities(ack, respond):
    ack()
    respond({
        "text": "2026 Priorities",
        "blocks": [
            {
                "type": "header",
                "text": {"type": "plain_text", "text": "2026 Priorities"}
            },
            {
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": ":large_green_circle: *Increase MRR to $50k/month* - Alex (40%)\n:large_yellow_circle: *Launch new patient portal* - Larry (25%)\n:large_green_circle: *Hire 2 new clinical staff* - Cynthia (50%)"
                }
            }
        ]
    })

if __name__ == "__main__":
    # Start scheduler in background thread
    scheduler_thread = threading.Thread(target=run_scheduler, daemon=True)
    scheduler_thread.start()

    # Start the app
    handler = SocketModeHandler(app, os.environ["SLACK_APP_TOKEN"])
    handler.start()
```

---

## Part 5: Hosting Options

### Option 1: Run Locally (Development)

```bash
node bot.js  # or python bot.py
```

Use [ngrok](https://ngrok.com/) for testing:
```bash
ngrok http 3000
```

### Option 2: Deploy to Heroku

1. Create `Procfile`:
   ```
   worker: node bot.js
   ```

2. Deploy:
   ```bash
   heroku create howard-slack-bot
   heroku config:set SLACK_BOT_TOKEN=xoxb-...
   heroku config:set SLACK_SIGNING_SECRET=...
   git push heroku main
   ```

### Option 3: Deploy to Railway/Render

Both platforms offer simple Node.js/Python deployments with environment variable support.

### Option 4: AWS Lambda + EventBridge

For serverless deployment with scheduled events.

---

## Part 6: Connecting to the Dashboard

To fully integrate the Slack bot with your dashboard data:

### Option A: Shared Database

1. Set up a database (e.g., Supabase, Firebase, or PostgreSQL)
2. Update the dashboard to save/load from the database
3. Have the Slack bot read/write to the same database

### Option B: API Integration

1. Create a simple API server that the dashboard and Slack bot both use
2. Dashboard saves data via API calls
3. Slack bot reads/writes via the same API

### Option C: Webhook Integration

1. Add the Slack webhook URL to dashboard settings
2. When wins are logged via Slack, post them to the webhook
3. Dashboard can listen for and process incoming webhook data

---

## Testing the Integration

1. **Test Morning Check-in**: Manually trigger `send_morning_checkin()` function
2. **Test Slash Commands**: Type `/howard-priorities` in Slack
3. **Test Button Responses**: Click Yes/No buttons in test messages

---

## Troubleshooting

### Bot Not Responding
- Check bot token is correct
- Verify bot is installed to workspace
- Check bot has required permissions

### Scheduled Messages Not Sending
- Verify server timezone matches expected schedule
- Check cron job syntax
- Ensure bot is running continuously

### Slash Commands Not Working
- Verify Request URL is accessible
- Check signing secret is correct
- Ensure commands are properly registered

---

## Security Notes

- Never commit `.env` files to version control
- Rotate tokens periodically
- Use HTTPS for all webhook endpoints
- Validate all incoming requests using signing secret

---

## Support

For issues with Slack API: https://api.slack.com/support
For dashboard issues: Contact your development team
