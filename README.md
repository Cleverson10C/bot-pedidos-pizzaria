# 🍕 Bot de Pedidos para Pizzaria

<p align="center">
  <a href="docs/images/pizzaria-whatsapp-cardapio.webp"><img src="docs/images/pizzaria-whatsapp-cardapio.webp" alt="Exemplo de conversa em que o bot apresenta o cardápio da pizzaria" width="47%"></a>
  <a href="docs/images/pizzaria-whatsapp-confirmacao.webp"><img src="docs/images/pizzaria-whatsapp-confirmacao.webp" alt="Exemplo de confirmação com pizza, forma de pagamento e endereço" width="47%"></a>
</p>

*Exemplos ilustrativos do cardápio e da confirmação no WhatsApp.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-22272E?style=for-the-badge&logo=flask&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-BA163E?style=for-the-badge&logo=twilio&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A52A2A?style=for-the-badge&logo=sqlalchemy&logoColor=white)

## 📋 Sobre o projeto

O **Bot de Pedidos para Pizzaria** demonstra um atendimento pelo WhatsApp que conduz o cliente da consulta ao cardápio até a confirmação do pedido.

### Como funciona na prática

1. O bot apresenta os sabores e espera que o cliente escolha pelo número. Depois pede a forma de pagamento e o endereço de entrega.
2. A conversa termina com um resumo que reúne pizza, forma de pagamento e endereço. Há também uma rota separada que recebe pedidos do formulário web, salva os itens e tenta enviar uma notificação pelo WhatsApp.

### Como o projeto é construído

O Flask recebe as mensagens do Twilio, mantém a etapa da conversa em memória e usa SQLAlchemy para os pedidos recebidos pelo formulário.

## ✨ Funcionalidades

- Recebimento de pedidos via WhatsApp
- Resposta automática e conversacional
- Integração com banco de dados usando SQLAlchemy
- Interface web para acompanhamento dos pedidos
- Modularização do código para facilitar manutenção
- Proteção de credenciais sensíveis (Twilio)

## 🗂️ Estrutura do projeto

```
app.py                # App principal Flask, rotas e lógica de negócio
app_factory.py        # Criação da aplicação e inicialização do banco
whatsapp_twilio.py    # Integração com Twilio para envio de mensagens
config_twilio.py      # Credenciais do Twilio (não versionado)
db_models.py          # Modelos do banco de dados
index.html            # Página principal
script.js             # Scripts JS da interface
style.css             # Estilos da interface
requirements.txt      # Dependências do projeto
Procfile              # Comando de inicialização para deploy
.gitignore            # Arquivos/pastas ignorados pelo Git
```

## 🚀 Como executar

1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure suas credenciais Twilio em `config_twilio.py` (não suba este arquivo para o GitHub).
3. Execute o app Flask:
   ```bash
   python app.py
   ```
4. Para testes com WhatsApp, use o sandbox do Twilio e configure o webhook.

## 🌐 Deploy

- O deploy pode ser feito facilmente no Render ou Heroku.
- O arquivo `Procfile` já está configurado para uso com Gunicorn:
  ```
  web: gunicorn app:app
  ```

## 📌 Observações

- O arquivo `config_twilio.py` está listado no `.gitignore` para proteger suas credenciais.
- O sandbox do Twilio possui limite de mensagens por dia.

## 📄 Licença

Este projeto está licenciado sob a Licença MIT. Veja o arquivo LICENSE para mais detalhes.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
