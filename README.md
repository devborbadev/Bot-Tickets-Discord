# Bot de Tickets para Discord

Bot desenvolvido em Python com discord.py para organizar solicitações de suporte por meio de canais privados.

## Funcionalidades

- Comando `/painel-tickets` para publicar um painel interativo.
- Quatro categorias de atendimento: venda, compra, denúncias e dúvidas.
- Criação de canais privados para cada ticket.
- Controle de acesso para o autor do ticket e a equipe.
- Verificação para evitar mais de um ticket aberto por usuário.
- Confirmação antes de fechar um ticket.
- Geração opcional de transcript em canal de logs.

## Tecnologias

- Python
- discord.py
- python-dotenv

## Configuração

1. Clone o repositório.
2. Crie e ative um ambiente virtual.
3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Crie um arquivo `.env` na raiz do projeto com as variáveis:

   ```env
   DISCORD_TOKEN=seu_token
   GUILD_ID=id_do_servidor
   STAFF_ROLE_ID=id_do_cargo
   LOG_CHANNEL_ID=id_do_canal_de_logs
   ```

   `LOG_CHANNEL_ID` é opcional.

5. Execute:

   ```bash
   python bot.py
   ```

## Implantação

O repositório inclui um `Procfile` para plataformas de hospedagem compatíveis. Configure as mesmas variáveis de ambiente no painel da plataforma.

## Segurança

Nunca publique o token do bot ou o arquivo `.env`. Mantenha os IDs e credenciais sensíveis nas variáveis de ambiente.
