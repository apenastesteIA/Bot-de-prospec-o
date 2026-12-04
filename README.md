# Prospeccao Inteligente

Aplicacao web de prospeccao B2B com painel privado, pesquisa local pelo Google Places API, CRM SQLite, trilha de auditoria, qualificacao com evidencias, rascunhos assistidos por IA e integracao com a WhatsApp Business Cloud API oficial.

## Requisitos

- Node.js 22 ou superior (utiliza o modulo embutido `node:sqlite`).
- Uma chave habilitada para Google Places API (New) para pesquisar estabelecimentos.
- Opcional: chave Tavily para pesquisa web complementar e chave da OpenAI API para rascunhos contextualizados. Sem ela, o sistema usa um modelo local simples.
- Para enviar mensagens: WhatsApp Business Platform configurada, numero remetente, token, template aprovado pela Meta e consentimento elegivel por destinatario.

## Rodar localmente

```sh
cp .env.example .env
# Edite .env e defina ao menos ADMIN_PASSWORD e SESSION_SECRET
set -a; . ./.env; set +a
npm start
```

Abra `http://localhost:3000`. O banco SQLite e criado em `data.sqlite` (ou em `DATABASE_PATH`). Mantenha o arquivo fora do controle de versao e faça backups protegidos.

Em ambientes de producao, injete as variaveis por secret manager do provedor. Use HTTPS, defina limites de acesso e retenção adequados e restrinja o acesso ao painel. O app nao possui cadastro publico; o acesso usa uma senha de operador configurada no servidor.

## Configurar integrações

1. No Google Cloud, habilite Places API (New), restrinja a chave por API e defina `GOOGLE_PLACES_API_KEY`. A busca percorre ate cinco paginas, dentro do limite de 100 por execucao.
2. Opcional: defina `OPENAI_API_KEY` e `OPENAI_MODEL` para sugestoes de mensagem. Os dados de lead enviados ao provedor devem ser avaliados conforme sua politica de privacidade.
3. Opcional: defina `TAVILY_API_KEY` para pesquisa web com links e trechos associados ao lead.
4. Configure a WhatsApp Business Cloud API oficial e as credenciais `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_API_VERSION` e `SENDER_BUSINESS_NAME`.
5. Cadastre no painel os nomes exatos dos templates aprovados no WhatsApp Manager. Marque como aprovado somente apos confirmacao no Manager.
6. Configure o callback `https://SEU_DOMINIO/webhooks/whatsapp` e o `WHATSAPP_VERIFY_TOKEN` na Meta. O webhook registra palavras de descadastro reconhecidas.

## Fluxo de contato

- O Google Places retorna dados e site listado. Se nao houver `websiteUri`, o painel registra “nao localizado nesta fonte”; nao conclui que o comercio inexiste ou nao possui site.
- O score e deterministico e as evidencias guardam fonte e data. A IA nunca e usada para inventar dados nem liberar contato.
- Para envio, o operador registra o opt-in e sua origem/data, documenta e revisa a base legal, escolhe template aprovado, revisa o rascunho e aprova o contato. O endpoint verifica todos esses campos novamente.
- Numero publico ou listado no Google nao vale como opt-in. Sem opt-in registrado, template aprovado, aprovacao humana e demais verificacoes, o envio e bloqueado.
- Descadastros suprimem o destinatario. O sistema envia exclusivamente mensagens de template pela API oficial; nao automatiza WhatsApp Web.

## Rotas operacionais

- `GET /health`: estado do processo.
- `POST /api/login`, `POST /api/logout`: sessao de operador.
- `POST /api/search`: pesquisa local, limitada a 100 resultados por execucao (a API Places retorna ate 20 por chamada).
- `GET /api/leads`, `GET /api/leads/:id`, `PATCH /api/leads/:id`: CRM e revisao.
- `POST /api/leads/:id/draft`, `/approve`, `/send`, `/suppress`: ciclo de abordagem com verificacao deterministica.
- `GET/POST /api/templates`: cadastro local de templates e estado de aprovacao.
- `GET /api/events`, `GET /api/searches`: auditoria e historico.
- `GET/POST /webhooks/whatsapp`: verificacao e processamento basico de opt-out.

## Limitacoes conhecidas para lancamento

A pesquisa Google Places usa Text Search com no maximo 20 resultados por requisicao; a interface limita o total salvo a 100, mas para cobrir ate 100 sao necessarias consultas/paginacao aprovadas pelo fornecedor. O analisador tecnico faz uma requisicao HTTP limitada a sites publicos informados pelo Places, registra status, titulo e sinais basicos; bloqueia enderecos IP privados e nao segue redirecionamentos. A pesquisa web opcional guarda URLs e trechos da fonte Tavily. O webhook registra opt-outs e deve ser publicado em HTTPS com validacao de assinatura do provedor antes de uso publico; a verificacao basica de token cobre somente o handshake GET. Configure monitoramento, backups, retencao e politicas aplicaveis antes de operar com dados reais.
