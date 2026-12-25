# Manual operacional — Black Friday Price Monitor

Revisão: 25/12/2026. Base: documentação versionada consultada. Confira HEAD, CI e configuração vigente antes de agir. Não registre valores de secrets, chaves ou dados pessoais. Em cada mudança, atualize este manual com finalidade, executor, ambiente, pré-requisitos, comando, saída esperada, autorização, falhas, rollback e evidência. Estados documentados não equivalem a validação ao vivo.

## Identidades
Mantenedor: define orçamento, marcas, tensão, cotas e autorizações. Actions: coleta manual, testes, SQLite/histórico e Telegram; permissões de escrita apenas para persistência prevista. TAVILY_API_KEY, TELEGRAM_BOT_TOKEN e TELEGRAM_CHAT_ID em secrets/ambiente privado, nunca valores no Git. Comprador humano confirma vendedor/oferta/entrega e decide compra; sem compra automática.

## Processos
| ID | Por quê | Como / ambiente | Saída |
|---|---|---|---|
| BF-01 | Configurar filtro | Side-by-side 220 V explícita, até R$5.000 antes de frete, Electrolux/Midea/LG/Samsung/Brastemp (config atual a conferir) | urls.json apenas URLs autorizadas |
| BF-02 | Testar | Python3.12; pip install -r requirements.txt; python -m unittest -v test_discovery test_telegram | Testes offline antes da coleta |
| BF-03 | Descobrir | python discovery.py em ambiente autorizado, ou monitor.yml manual | candidatos, motivos rejeitados, cotas e busca alternada |
| BF-04 | Monitorar | python monitor.py ou Actions monitor.yml | prices.db, candidates.json, rejected.json, alertas e health |
| BF-05 | Conferir oferta | Abrir anúncio, confirmar modelo/220V/novo/estoque/vendedor/frete e parcelamento | candidato não é oferta verificada |
| BF-06 | Agendar/pausar | Agendamento pausado por decisão anterior; somente manual. Não reativar sem autorização e cálculo de cotas | Conferir YAML e orçamento, nunca contornar limite |

Falhas: quota/API/JSON-LD, marca ou tensão ausente => rejeitar/validar manualmente, não alterar filtro para forçar aceite. Não contatar varejista nem comprar por automação. Preserve histórico, revise falha Telegram antes de retry; deduplicação não garante entrega exatamente uma vez. Sem cobertura atual confirmada.