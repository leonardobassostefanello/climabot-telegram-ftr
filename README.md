# Chatbot de Clima no Telegram

Chatbot feito em n8n que informa a temperatura atual de cidades do Brasil. O usuário envia a cidade e o estado pelo Telegram, o workflow consulta a API da OpenWeather e responde com a temperatura em °C. Se a cidade não for encontrada, o bot envia uma mensagem de erro com o formato correto.

## Variáveis e credenciais

| Nome | Onde obter | Onde inserir |
|---|---|---|
| `OPENWEATHER_API_KEY` | [OpenWeather → API keys](https://home.openweathermap.org/api_keys) | Variável de ambiente do n8n |
| `TELEGRAM_BOT_TOKEN` | Comando `/newbot` no [@BotFather](https://t.me/BotFather) | Credencial **Telegram API** no n8n |

**OpenWeather:** inicie o n8n com estas variáveis de ambiente:

```
OPENWEATHER_API_KEY=sua_chave
N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```

A segunda é necessária no n8n 2.x, que bloqueia o uso de `$env` nos workflows por padrão.

**Telegram:** no n8n, crie uma credencial do tipo **Telegram API** com o nome `Telegram Bot` e cole o `TELEGRAM_BOT_TOKEN` no campo **Access Token**.

## Como importar o workflow

1. Baixe o arquivo `workflow-chatbot-telegram.json`.
2. No n8n, crie um workflow vazio e clique em **⋯ → Import from File**.
3. Selecione o arquivo baixado.
4. Nos quatro nós do Telegram, confira se a credencial `Telegram Bot` está selecionada.

## Como executar

1. Salve e publique o workflow. O n8n precisa estar acessível por uma URL HTTPS, exigência do Telegram.
2. Envie uma cidade ao bot no formato `Cidade,UF` ou `Cidade,UF,BR`.

| Mensagem enviada | Resposta esperada |
|---|---|
| `Curitiba, PR` | 🌤️ A temperatura em Curitiba é de 20°C. |
| `São Paulo,SP,BR` | 🌤️ A temperatura em São Paulo é de 22°C. |
| `Salvador, BA` | 🌤️ A temperatura em Salvador é de 28°C. |
| `Grifnória` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |

A temperatura varia conforme o momento da consulta.
