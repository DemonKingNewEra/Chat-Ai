# Shadow Chat — Android + n8n

A starter Android chat app with a dark Compose UI and configurable n8n webhook.

## Build APK
1. Upload the contents of this project to your GitHub repository.
2. Open **Actions** → **Build Android APK** → **Run workflow**.
3. When complete, open the workflow run and download `shadow-chat-debug-apk` from Artifacts.
4. Extract the ZIP and install `app-debug.apk` on your Android phone.

Pushes to `main` or `master` also trigger a build.

## Connect n8n
1. Create a workflow with a **Webhook** trigger.
2. Set method to `POST`, response mode to **Respond to Webhook** (or configure the webhook to respond after the workflow).
3. Add your AI/chat node and connect its response to a **Respond to Webhook** node.
4. The app sends JSON with both `chatInput` and `message` fields.
5. The app reads `output`, `response`, `text`, or `message` from JSON; plain-text responses are also displayed.
6. Copy the production webhook URL into the app's ⚙ settings.

Example response:
```json
{ "output": "Hello from your n8n workflow!" }
```

## Notes
- Use the production webhook URL with the workflow activated.
- This starter sends messages to n8n over HTTPS when your n8n endpoint supports it.
- Avoid exposing private workflow URLs publicly. For production, add authentication/rate limits to the webhook.
- Chat history currently lives only in the current app session; persistent history is planned for a follow-up.
- `usesCleartextTraffic` is enabled to support local HTTP testing. Prefer HTTPS for real use.
