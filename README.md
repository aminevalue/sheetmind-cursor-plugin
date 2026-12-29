# SheetMind AI for Cursor

<img src="assets/logo.svg" width="72" alt="SheetMind AI">

Connect your [SheetMind AI](https://sheetmindai.com) account to Cursor and work with your business while you build.

- **Use your business knowledge**: your profile, products, services, FAQs and the instructions your AI Agent follows.
- **Import landing pages**: send an HTML page with its CSS and pictures from your project. It arrives as a private draft you can edit in SheetMind AI.
- **Work with your business**: find and update leads, read recent customer conversations and your agent's reports.

## Requirements

The plugin is free. To use it you need a SheetMind AI account with an **active paid SheetMind AI plan**, bought on [sheetmindai.com](https://sheetmindai.com), not through Cursor. Without one you cannot connect.

## Connect

1. Install the plugin.
2. In Cursor, open **Customize** (or the MCP settings) and choose **Connect** next to `sheetmind-ai`.
3. Sign in to SheetMind AI, check what may be read and changed, and press **Allow**. There are no keys to copy and nothing to configure.

## Try it

- "Use my SheetMind AI business knowledge to write the pricing section of this website."
- "Import the landing page in this project into SheetMind AI as a draft."
- "Which leads are waiting in my pipeline?"

## What stays under your control

- Changes to knowledge, your agent, published pages and leads are previewed first and applied only after you agree.
- Nothing is published until you confirm it. The plugin cannot send messages to your customers, delete anything, or see passwords, keys or payment details.
- Creating or moving a lead can start automations you set up. The preview names them.
- Disconnect at any time in SheetMind AI under Settings > Integrations > Cursor.

## Data

This plugin connects Cursor to `https://sheetmindai.com/cursor/mcp` over HTTPS with OAuth sign-in. What is needed to answer you, which can include your customers' names, phone numbers and messages, is sent to Cursor and the AI model you use in it. It contains no code that runs on your computer. Importing files uses `curl`, which Cursor shows you before running unless you allow commands automatically.

[Guide](https://sheetmindai.com/cursor/guide) · [Privacy policy](https://sheetmindai.com/privacy) · [Terms](https://sheetmindai.com/terms) · [Support](https://sheetmindai.com/support) · contact@sheetmindai.com

## License

The files in this repository are released under the [MIT License](LICENSE). The SheetMind AI name and logo are trademarks of SheetMind AI LLC and are not licensed by it. The SheetMind AI service is a separate product under its own [terms](https://sheetmindai.com/terms).
