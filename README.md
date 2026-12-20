# Quantum Journey – Chatbot de WhatsApp

Backend de um chatbot de WhatsApp desenvolvido para a Quantum Journey na Residência em Software (Porto Digital + UNIT + Quantum Journey).

O bot conversa com o aluno pelo WhatsApp, faz o cadastro (nome, CPF e e-mail), aplica um questionário de anamnese sobre o aprendizado de inglês e, com base nas respostas, gera um plano de estudo personalizado usando o Google Gemini. Os dados do usuário e as respostas ficam salvos em MySQL.

## Tecnologias

- Python 3.11
- Django 5.1
- MySQL (via `mysqlclient`)
- Twilio (API de WhatsApp e respostas em TwiML)
- Google Gemini (`gemini-1.5-flash`, via `google-generativeai`)

## Como funciona

1. A Twilio recebe a mensagem do usuário no WhatsApp e envia para o webhook `POST /whatsappbot/receive_message/`.
2. Se o número ainda não está cadastrado, o bot pede nome, CPF e e-mail.
3. Em seguida, o bot faz as 6 perguntas do questionário (nível de inglês, experiência, objetivo, tempo disponível, métodos já usados e dificuldades) e valida cada resposta.
4. Ao final, as respostas são enviadas ao Gemini, que devolve um plano de estudo curto e personalizado.
5. O cadastro e as respostas ficam salvos na tabela `whatsappbot_userresponse`.

## Estrutura

```
chatbot/                 # projeto Django (settings, urls, wsgi/asgi)
whatsappbot/             # app do bot
  models.py              # modelo Userresponse (telefone, nome, CPF, e-mail, respostas)
  views.py               # webhook, fluxo de cadastro, questionário e chamada ao Gemini
  urls.py                # rota do webhook
  migrations/
estrutura_chatbotdb.sql  # script de criação do banco
manage.py
requirements.txt
```

## Como rodar

1. Clone o repositório e crie um ambiente virtual:

```bash
git clone https://github.com/davisantbjj/Projeto-quantum-journey.git
cd Projeto-quantum-journey
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

2. Copie o arquivo `.env.example` para `.env` e preencha a chave do Gemini, a `SECRET_KEY` do Django e os dados do banco. O `.env` fica fora do repositório (está no `.gitignore`).

3. Crie o banco `chatbotdb` no MySQL (o script `estrutura_chatbotdb.sql` tem a estrutura) e rode as migrações:

```bash
python manage.py migrate
```

4. Suba o servidor:

```bash
python manage.py runserver
```

5. Exponha a porta local (por exemplo com ngrok) e cadastre a URL `https://SEU-ENDERECO/whatsappbot/receive_message/` como webhook de mensagens no sandbox de WhatsApp da Twilio.

## Autor

Davi Santana Loz – [LinkedIn](https://www.linkedin.com/in/davi-santana-loz-b33819206/) · [GitHub](https://github.com/davisantbjj)
