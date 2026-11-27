# Bate-Papo UOL (API)

API REST de uma sala de bate-papo em tempo real: os participantes entram na sala, trocam mensagens públicas e privadas e são removidos automaticamente quando ficam inativos.

## Tecnologias

- Node.js e Express
- MongoDB (driver oficial `mongodb`)
- Joi (validação dos dados)
- Day.js (horário das mensagens)
- dotenv e cors

## Funcionalidades

- Entrada de participantes com nome único e mensagem automática "entra na sala..."
- Envio de mensagens públicas (`message`) e privadas (`private_message`)
- Listagem das mensagens que o usuário pode ver, com limite opcional
- Atualização de presença (status) do participante
- Remoção automática de quem fica mais de 10 segundos sem enviar status, com mensagem "sai da sala..." (verificação a cada 15 segundos)

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/participants` | Entra na sala. Corpo: `{ "name": "João" }` |
| `GET` | `/participants` | Lista os participantes ativos |
| `POST` | `/messages` | Envia uma mensagem. Header `User`; corpo: `{ "to": "Todos", "text": "oi", "type": "message" }` |
| `GET` | `/messages?limit=50` | Lista as mensagens visíveis para o usuário do header `User` |
| `POST` | `/status` | Mantém o participante do header `User` ativo |

Respostas de erro: `422` para dados inválidos, `409` para nome já em uso e `404` para participante não encontrado.

## Como rodar

É preciso ter o Node.js e um MongoDB (local ou Atlas).

```bash
git clone https://github.com/MilenaKozima/projeto13-batepapo-uol-api.git
cd projeto13-batepapo-uol-api
npm install
```

Crie um arquivo `.env` na raiz:

```
DATABASE_URL=mongodb://localhost:27017/batepapo
```

```bash
npm run dev
```

A API fica disponível em `http://localhost:5000`.
