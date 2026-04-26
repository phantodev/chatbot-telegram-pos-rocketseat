# 🤖 Chatbot Telegram - Temperatura do Brasil

Projeto desenvolvido para a pós-graduação.

Este chatbot recebe uma mensagem no Telegram no formato:

Cidade,UF,BR

Exemplo:

Curitiba,PR,BR

E responde com a temperatura atual da cidade utilizando a API OpenWeather.

---

# 🚀 Tecnologias utilizadas

- n8n
- Telegram Bot API
- OpenWeather API
- Docker
- GitHub

---

# 📦 Arquivos do projeto

- workflow-chatbot-telegram.json
- docker-compose.yml
- README.md

---

# ▶️ Como rodar o projeto

## 1. Clonar repositório

```bash
git clone https://github.com/phantodev/chatbot-telegram-pos-rocketseat.git
```

## 2. Criar arquivo .env

```env
OPENWEATHER_API_KEY=sua_chave
TELEGRAM_BOT_TOKEN=seu_token
NGROK_AUTHTOKEN=seu_token_ngrok
WEBHOOK_URL=sua_url_ngrok
```

## 3. Subir containers

```bash
docker compose up -d
```

## 4. Abrir n8n

http://localhost:5678

---

# 🤖 Como usar

No Telegram envie:

Curitiba,PR,BR

Resposta esperada:

🌤️ A temperatura em Curitiba é de 23°C.

---

# ❌ Tratamento de erros

Entrada inválida:

Digite algo como: CityError,PR,BR

Resposta:

❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).

---

# 🔐 Segurança

Nenhuma credencial real foi enviada neste repositório.

---

# 👨‍💻 Autor

Projeto acadêmico desenvolvido por Carlos Eduardo Marçal Burko.
