# Arcana Canvas

[Open the table](https://edsilf.github.io/arcana-canvas/) · [Download the offline edition (ZIP)](https://edsilf.github.io/arcana-canvas/Arcana-Canvas-Offline.zip)

Arcana Canvas is a free, interactive tarot table. Draw a single card, try a geometric spread or arrange the cards by hand. The default setup shuffles 33 cards from the full deck of 78 into your playable deck.

## Play offline

1. Download the [offline ZIP](https://edsilf.github.io/arcana-canvas/Arcana-Canvas-Offline.zip) and extract it.
2. Open `ArcanaCanvas-0.9.0.html` in your browser. Keep that file wherever you want to use it.

The card art and controls are built into the file. You can disconnect from the internet before you open it. No account, plugin or server is required.

## First draw

- Double-click or double-tap the deck to draw a card. Use the eye to flip it.
- Drag a card to place it. Double-click or double-tap a card for a closer look.
- Choose a numbered layout for a spread. **Clear** returns the cards to the deck.
- Open **How to play** for more controls and the offline download on the web edition.

**Save** stores a snapshot in your current browser when local storage is available. Saved tables do not automatically transfer between the website and your downloaded copy.

## Build a personal ChatGPT plugin with Render

The website and offline HTML work independently and use **zero Render hours**. To create your own ChatGPT plugin, build a separate MCP server and adapt the interface for ChatGPT. The HTML download alone is a standalone app.

1. Follow [OpenAI’s MCP server and UI quickstart](https://developers.openai.com/plugins/build/app-quickstart). One possible design uses a tool that draws cards and a widget that displays the spread.
2. Deploy your server to your own [Render web service](https://render.com/docs/web-services). The Free instance type is an option for personal projects and testing.
3. If your account or workspace allows custom MCP servers, [connect the HTTPS endpoint in ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt). Use the server’s MCP path, typically `/mcp`, and configure authentication.

[Render’s free tier](https://render.com/docs/free) includes **750 free instance hours per workspace per calendar month** shared by all Free web services in that workspace. A service spins down after 15 minutes without incoming traffic and stops using hours until it wakes up. If the workspace uses all 750 hours, its free services pause until the next month. Bandwidth and build minutes have separate limits.

## License

The original Arcana Canvas oracle card engine, interface and documentation are licensed under the [MIT License](LICENSE). You may use, modify, distribute and sell this software. Keep the copyright and permission notices with copies or substantial portions.

The bundled libraries retain their own licenses. See the `third-party-notices` section of the HTML source. Check the rights to the card artwork separately.

**Disclaimer:** For entertainment, informational, educational purposes only. Do your own research. Provided as-is, no warranty, the author accepts no responsibility for any losses, damages, injury caused.

Arcana Canvas · Classic 78 Tarot Engine · 0.9.0
