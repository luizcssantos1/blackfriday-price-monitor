# Black Friday Price Monitor

[English](README.md) · **Português (Brasil)**

![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![SQLite](https://img.shields.io/badge/storage-SQLite-003B57) ![Schedule](https://img.shields.io/badge/schedule-paused-lightgrey) [![Monitor](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml/badge.svg)](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml)

Automação Python para descobrir e monitorar possíveis ofertas de geladeiras, com histórico SQLite e notificações no Telegram.

**Status:** jobs pausados, inclusive em disparo manual. O workflow foi preservado, mas seu job é bloqueado incondicionalmente.

## Funcionalidades
- Geladeiras Side by Side, 220 V explícito e preço total até R$ 5.000 sem frete.
- Marcas: Electrolux, Midea, LG, Samsung e Brastemp.
- Descoberta via Tavily, proteção de cotas por hora/mês e pesquisas alternadas.
- Monitoramento direto apenas de URLs autorizadas em `urls.json`, com JSON-LD compatível e estoque informado.
- Histórico SQLite, candidatos aceitos/rejeitados, alertas Telegram e relatório de saúde.

## Configuração
Use Python 3.12. Instale com `pip install -r requirements.txt`. Cadastre URLs autorizadas em `urls.json`. Configure variáveis locais ou secrets do Actions: `TAVILY_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`. Nunca versione credenciais. Confirme as cotas do provedor antes de ativar a descoberta.

## Execução local
```sh
python -m unittest -v test_discovery test_telegram
python discovery.py
python monitor.py
```

## CI/CD e dados
O workflow [Monitor de geladeiras](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml) quando reativado e disparado manualmente, executa testes, descoberta, monitoramento e relatório de saúde. A permissão de escrita permite persistir `prices.db`, `candidates.json` e `rejected.json`. Não há métricas atuais de cobertura ou quantidade de testes aprovados confirmadas.

## Limitações
Candidatos não são ofertas verificadas. Confirme modelo, vendedor, condição, estoque, tensão, frete para Brasília e preço total parcelado. Respeite cotas e políticas dos provedores. Não contorne restrições de acesso.

## Roadmap
- [ ] Pipeline de testes isolada de requisições externas
- [ ] Relatórios de cobertura
- [ ] Validação de modelo e parcelamento
- [ ] Dashboard de histórico de preços

## Licença
Não foi encontrado arquivo de licença; direitos de reutilização não especificados.
