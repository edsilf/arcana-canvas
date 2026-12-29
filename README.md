# Arcana Canvas

[Play Arcana Canvas](https://edsilf.github.io/arcana-canvas/) · [Open 1.0](https://edsilf.github.io/arcana-canvas/#v1.0) · [Open 0.9](https://edsilf.github.io/arcana-canvas/#v0.9)

Arcana Canvas is a free, interactive tarot table. Start with a 33-card session drawn from the full deck of 78. Draw one card, choose a spread, or arrange the cards by hand.

## Choose a version

The table opens in **1.0**. Choose **0.9** or **1.0** at the top to switch. Each table stays open as you switch within the same tab. Use **Save** before reloading or closing the tab. Each version has its own save and skin presets in the current browser. Existing 0.9 saves still open in 0.9.

## What's new in 1.0

- **Classic, Luna and Sol** are available beside the help button. Choose one to switch all 78 faces, the back, the table and the menu together without changing the spread.
- To hide the skin selector, hover just above the upper-right corner of **Sol** and click the small downward triangle. Click or tap the same spot to bring the selector back. You can also use Tab to find the triangle and Enter to toggle it.
- Mix artwork using the four menus. Choose **Customize…** to add your own images. Each menu shows the choice in use, even when several editors are open.
- **Save** remembers the artwork and layout. To try a different deck size, choose **Customize…** under **Card Front**, open its arrow and enable **Custom #**. A custom deck can have 1–200 slots. Unskinned slots in a nonstandard deck show their numbers.

## Play offline

| Edition | Download | File to open after extraction |
| --- | --- | --- |
| 1.0 with Classic, Luna and Sol | [1.0 ZIP](https://edsilf.github.io/arcana-canvas/Arcana-Canvas-1.0-Offline.zip) | `ArcanaCanvas-1.0.0.html` |
| Original 0.9 | [0.9 ZIP](https://edsilf.github.io/arcana-canvas/Arcana-Canvas-Offline.zip) | `ArcanaCanvas-0.9.0.html` |

Each download is a standalone edition with the artwork built in. Extract the ZIP and open the HTML file in a browser. The version switcher is on the website. Offline play requires no account, plugin, connection or server. Custom images stay on your device.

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

Arcana Canvas · Classic 78 Tarot Engine · 1.0.0 and 0.9.0
