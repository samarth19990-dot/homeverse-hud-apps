# Homeverse HUD add-on

1. Start the add-on, then open **Homeverse HUD** in the sidebar. Because you are signed in to Home Assistant, you create the owner account without a setup code.
2. In your account menu, open **Family** and create an invite link for each person. They choose their own email, password and PIN.
3. Family members open `http://homeassistant.local:8099` on their phone or iPad and choose **Add to Home Screen**.
4. The assistant works right away on the Pi (lights, locks, scenes, shopping list, recipes, timers, weather). Optional: connect an AI model in **Settings → Assistant** for other questions, and set `public_url` to your https address to let people connect Google, Microsoft or Spotify.
5. Hands-free: open the dashboard from its https address (the Home Assistant app, Nabu Casa or Tailscale https), tap the assistant → **🎙 Hands-free** and turn on **Listen for “Hey Jarvis”**. The wake word runs on the screen itself; the hub downloads the open "Hey Jarvis" model from GitHub once. Pick HomePods there to have the assistant speak on them.

The add-on talks to Home Assistant with its own Supervisor token. No browser ever receives a Home Assistant token. Data lives in the add-on's `/data` folder and is included in Home Assistant backups.
