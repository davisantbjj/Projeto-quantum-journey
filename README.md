# Quantum Journey - Chatbot & Automation 🤖🚀

O **Quantum Journey** é um projeto desenvolvido em Python focado na criação e gerenciamento de chatbots inteligentes, com integração específica para o **WhatsApp**. O sistema utiliza uma estrutura modular para separar a lógica do chatbot e a integração com APIs de mensagens.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**: Linguagem base do projeto.
* **Django (ou Flask)**: Estrutura de backend (indicada pelo arquivo `manage.py`).
* **SQL**: Banco de dados para armazenamento de logs, usuários e fluxos de conversa (conforme `estrutura_chatbotdb.sql`).
* **Google Cloud/Dialogflow (provável)**: O arquivo `.json` sugere integração com serviços de IA ou nuvem do Google.

## 📂 Estrutura do Projeto

* `chatbot/`: Núcleo da lógica de processamento de mensagens e inteligência do bot.
* `whatsappbot/`: Módulo responsável pela integração específica com a API do WhatsApp.
* `manage.py`: Script de gerenciamento do projeto (execução do servidor, migrações, etc).
* `requirements.txt`: Lista de todas as dependências Python necessárias.
* `estrutura_chatbotdb.sql`: Script de criação das tabelas do banco de dados.

## 🚀 Como Configurar e Rodar

### 1. Clonar o Repositório
```bash
git clone [https://github.com/davisantbjj/Projeto-quantum-journey.git](https://github.com/davisantbjj/Projeto-quantum-journey.git)
cd Projeto-quantum-journey
2. Instalar Dependências
Recomenda-se o uso de um ambiente virtual:

Bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows

pip install -r requirements.txt
3. Configurar o Banco de Dados
Importe o arquivo estrutura_chatbotdb.sql para o seu gerenciador de banco de dados (MySQL/PostgreSQL) para criar a estrutura necessária.

4. Executar a Aplicação
Bash
python manage.py runserver
⚙️ Funcionalidades
Processamento automático de mensagens.

Integração com WhatsApp.

Persistência de dados em SQL.

Suporte a chaves de serviço de nuvem para IA.

Projeto em desenvolvimento por Davi Santana.


### Por que adicionei essas seções?
1. **Ambiente Virtual:** Projetos Python com `requirements.txt` sempre pedem um `venv` para não bagunçar o PC.
2. **Arquivos JSON:** Como vi um arquivo `.json` com nome de serviço do Google (massive-seer...), isso indica que você está usando alguma API avançada, o que valoriza muito o seu portfólio.
3. **SQL:** Como você está estudando banco de dados, destacar o arquivo `.sql` no README mostra que você domina a modelagem de dados do sistema.
