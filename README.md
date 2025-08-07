AI Telegram Agent (n8n Workflow)

This project contains an exported n8n workflow configuration for integrating a Telegram bot with AI-powered responses. All sensitive data (IDs, tokens, webhook) have been removed and replaced with placeholders.
Installation & Setup

1. Clone the repository

git clone https://github.com/USERNAME/ai-telegram-agent-n8n.git
cd ai-telegram-agent-n8n

2. Create .env

Copy .env.example → .env and fill in your real values:

TELEGRAM_WEBHOOK_ID=
TELEGRAM_CREDENTIAL_ID=
TELEGRAM_ACCOUNT_NAME=

Never commit .env to a public repository.

3. Import into n8n

Run n8n locally or on a server.

In Credentials, create a connection to the Telegram Bot API.

Import workflows/telegram-agent.json using Import from File.

In the Telegram Trigger node, select your credentials.

Save and Activate the workflow.

4. Test the workflow

Send a message to the Telegram bot — it should respond using the AI model.
