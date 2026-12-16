# Pluggy Passport

[English](README.md)

[Abra a Carteira](https://passport.pluggy.ai/connections) e conecte seu banco. Se ele já estiver lá, escolha como quer usar seus dados.

## Conectar um agente de IA

1. [Abra a configuração do agente](https://passport.pluggy.ai/assistente) e escolha seu assistente.
2. Siga as instruções do assistente. Se ele pedir a URL do conector, copie a URL do MCP que aparece no Passport.
3. Confira as permissões solicitadas e autorize a conexão. Para testar, pergunte “Quais bancos você consegue ver?”

Nesse caso, você não precisa criar credenciais de API nem copiar IDs.

## Usar a API pelo seu servidor

1. Abra [Acesso via API](https://passport.pluggy.ai/acesso-api). Confirme seu CPF se solicitado. Crie uma equipe pessoal ou selecione uma da qual você seja proprietário.
2. Escolha as conexões que quer compartilhar e clique em **Criar acesso**. Guarde o Client ID e o Client Secret em segurança no servidor. O secret aparece uma única vez.
3. Em **Conexões na API**, procure o status **Disponível na API**. Copie o `itemId` abaixo do banco que quer consultar. Já criou o acesso? Comece por aqui.
4. Siga o [guia da API](https://passport.pluggy.ai/api-guide) para obter uma `apiKey` e consultar `GET /accounts?itemId=…`.

Cada conexão tem um ID próprio na sua aplicação. Os IDs da Carteira e do MCP não servem para essa consulta. O acesso pessoal não lista conexões em `GET /v2/items`. Você pode copiar o ID sem configurar um webhook.

Para alterar as conexões compartilhadas ou revogar o acesso, volte a [Acesso via API](https://passport.pluggy.ai/acesso-api).

## Feedback

Entre no [Discord](https://discord.gg/EanrwJADby) ou [abra uma issue](https://github.com/pluggyai/meu-pluggy/issues). Conte em qual passo travou. Não compartilhe credenciais, IDs ou dados financeiros.
