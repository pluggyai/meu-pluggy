# Pluggy Passport

[Português do Brasil](README.pt-BR.md)

[Open your Wallet](https://passport.pluggy.ai/en/connections) and connect your bank. If it's already there, choose how you want to use it.

## Connect an AI agent

1. [Open the agent setup](https://passport.pluggy.ai/en/assistente) and choose your assistant.
2. Follow the instructions for that assistant. If it asks for a connector URL, copy the MCP URL shown in Passport.
3. Review the requested permissions and approve the connection. Try asking “Which banks can you see?”

You can skip API credentials and item IDs for this setup.

## Use the API from your server

1. Open [API access](https://passport.pluggy.ai/en/acesso-api). Verify your CPF if prompted. Create a personal team or select one you own.
2. Choose the bank connections to share and select **Create access**. Store the Client ID and Client Secret securely on your server. The secret appears only once.
3. Under **Connections in the API**, look for **Available in the API**. Copy the `itemId` under the bank you want to query. Already have access? Start here.
4. Follow the [API guide](https://passport.pluggy.ai/en/api-guide) to get an `apiKey` and request `GET /accounts?itemId=…`.

Each ID belongs to that connection in your application. Wallet and MCP IDs won't work here. Personal access doesn't list connections via `GET /v2/items`. You can copy the ID without setting up a webhook.

You can change which connections you share or revoke access from [API access](https://passport.pluggy.ai/en/acesso-api).

## Feedback

Join [Discord](https://discord.gg/EanrwJADby) or [open an issue](https://github.com/pluggyai/meu-pluggy/issues). Tell us where you got stuck. Keep credentials, IDs and financial information private.
