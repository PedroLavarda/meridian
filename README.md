# Meridian

Acompanha o mercado financeiro por você: coleta notícias, usa IA para entender o que dizem sobre cada ativo e envia um resumo diário da sua carteira no WhatsApp.

> 🔒 Código-fonte privado. Este repositório é uma apresentação do projeto.

<!-- Adicione aqui um print ou GIF com dados fictícios: ![Meridian](screenshots/painel.png) -->

## O problema
Acompanhar várias fontes de notícia e cruzar tudo com a própria carteira toma tempo, e é fácil perder algo importante.

## Principais funcionalidades
- Coleta automática de notícias de portais financeiros via RSS
- IA identifica os ativos citados, o sentimento e resume cada notícia
- Carteira privada com ações, fundos imobiliários e renda fixa
- Cotações e indexadores atualizados automaticamente
- Sinal de atenção diário por ativo, sem recomendar compra ou venda
- Resumo diário no WhatsApp
- Métricas de evolução, comparação e concentração da carteira
- Planos Gratuito e Pro

## Stack
- **Backend:** Python 3.12, Django 5.2 + Django REST Framework, JWT
- **Tarefas assíncronas:** Celery e Redis
- **IA:** Gemini
- **Frontend:** Angular (standalone, zoneless, signals), design system próprio
- **Dados:** PostgreSQL
- **Infra:** Docker Compose, Caddy, Oracle Cloud, GitHub Actions

## Arquitetura
```
RSS -> Celery -> Gemini -> PostgreSQL -> API Django -> Painel Angular
                                    \-> Resumo diário no WhatsApp
```

## Decisões técnicas
- **Processamento compartilhado:** cada notícia é analisada uma vez para todos os usuários.
- **Isolamento de dados:** a carteira de cada pessoa é privada.
- **Cache de leitura:** no cliente e no Redis.
- **Deploy automático:** os testes rodam antes de cada publicação.

## Status
Em produção.
