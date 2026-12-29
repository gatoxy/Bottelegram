# Bot de Telegram em Python 🤖

Bot de Telegram construído em Python, com servidor Flask de apoio para manter o serviço online e coleta de informações de páginas públicas.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat&logo=telegram&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)

## Tecnologias

- **Python** — linguagem principal
- **pyTelegramBotAPI** — comunicação com a API do Telegram
- **Flask + Gunicorn** — servidor web de apoio (keep-alive / health check)
- **Requests + BeautifulSoup** — coleta e leitura de páginas públicas

## Estrutura

```text
.
├── bot.py            # lógica principal do bot
├── app.py            # servidor Flask de apoio
├── requirements.txt  # dependências
└── .env.example      # modelo das variáveis de ambiente
```

## Como rodar

```bash
pip install -r requirements.txt
cp .env.example .env   # preencha com o token do seu bot
python bot.py
```

## Configuração

O token do bot é lido de variável de ambiente (veja `.env.example`).

> ⚠️ Nunca publique tokens, senhas ou arquivos `.env` no repositório.
