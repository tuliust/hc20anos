---
status: canonical
owner: tuliust
last_verified: 2026-11-30
last_verified_commit: a4bb641788b7fcf018058a4c4453d6f0f4814f0c
source_files:
  - package.json
  - docs/00-visao-geral/fontes-de-verdade.md
  - docs/10-dominios/
  - docs/30-contratos/
  - docs/40-runbooks/
---

# Documentação canônica — EVENTOHC

> **Ciclo reduzido — 05/12/2026.** Para execução atual, consultar o [checkpoint no README](../README.md#ciclo-reduzido-projetos-2027--checkpoint-05122026) e o [plano central vigente](https://github.com/tuliust/projetos2027-automation/blob/main/RETOMADA.md). As revisões, baselines e roadmaps abaixo permanecem referências históricas e temáticas; não são ordens para retomar escopo ampliado. Candidato de segurança auditado no lockfile, com validação Windows e aceite pendentes. Sem alterações de banco ou produção nesta rodada.

Revisão editorial 30/11/2026. Estado de produto versionado: evento cancelado em 25/09, vendas encerradas, comunidade/acervo permanente. Fluxos financeiros são históricos e de conciliação; não reabrir vendas. Contribuições de fotos/memórias/enquetes válidas têm publicação direta desde 26/09, comentários desde 29/09, sem abolir autorização, privacidade e moderação posterior. Preserva contratos especializados e paths exigidos por geradores e audit:docs. A hierarquia identifica uma fonte responsável por assunto; o [índice técnico detalhado](index.md) é referência de inventário. **Governança da Frente 01 (30/11/2026):** consolidar documentação antes da execução técnica ordinária; usar conectores e VS Code manual quando necessário, sem depender de Codex. Não acionar CI/deploy, reativar banco, executar migrations/repair, cobrar, reembolsar, transferir, emitir ingresso, registrar check-in ou enviar comunicação real apenas para documentação. Procedimentos de execução são referências para janela autorizada e ambiente isolado; conferir gates vigentes antes de operar.

| Tema | Fonte responsável |
|---|---|
| Produto, estratégia e identidade | [Produto](00-visao-geral/produto.md), [glossário](00-visao-geral/glossario.md) |
| Arquitetura, runtime, fontes de verdade | [Arquitetura](00-visao-geral/arquitetura.md), [mapa](00-visao-geral/mapa-do-repositorio.md), [precedência](00-visao-geral/fontes-de-verdade.md) |
| Design e tokens | [Design System](DESIGN_SYSTEM.md) — draft até QA visual |
| Evento e CMS | [Evento e CMS](10-dominios/evento-e-cms.md) |
| Auth, papéis, pessoas, reivindicação e privacidade | [Auth](10-dominios/autenticacao-autorizacao-e-roles.md), [pessoas](10-dominios/pessoas-perfis-e-privacidade.md), [reivindicação](10-dominios/reivindicacao-de-perfil.md) |
| Mutirão de contatos | [Contato e privacidade](10-dominios/mutirao-contatos.md) |
| Fotos, acervo, memórias, enquetes e IA | [Fotos](10-dominios/acervo-fotos-e-moderacao.md), [comunidade](10-dominios/memorias-curiosidades-e-enquetes.md), [mini bio](10-dominios/mini-bio-por-ia.md) |
| Catálogo, checkout, pedidos, ingressos | [Catálogo](10-dominios/catalogo-de-ingressos.md), [pagamentos](10-dominios/checkout-e-pagamentos.md), [pedidos](10-dominios/pedidos-participantes-e-ingressos.md) |
| Operação, check-in, reembolsos | [Domínio operacional](10-dominios/checkin-reembolsos-e-operacao.md), [runbooks](40-runbooks/README.md) |
| Notificações transacionais | [Contrato](10-dominios/notificacoes-transacionais.md), [runbook](40-runbooks/notificacoes.md) |
| Banco, RLS, APIs e testes | [Contratos](30-contratos/README.md), [ADR](50-governanca/ADR/README.md) |
| Continuidade, ambiente e roadmap | [Continuidade](00-visao-geral/continuidade.md), [retomada](40-runbooks/desenvolvimento-local.md), [roadmap](ROADMAP.md) |

## Governança

[Política](50-governanca/politica-de-documentacao.md) e [processo](50-governanca/processo-de-atualizacao.md): canonical, generated, draft, historical, deprecated. Não promover draft por leitura estática. [Histórico](historico/README.md) preserva originais por blob, incluindo continuidade e preparação. Arquivos .original são cópias binárias, não páginas ativas. [Auditoria](../AUDITORIA_E_MAPA.md) documenta escopo e limitações. Planilha PROJETOS 2027 é fonte viva de ações/riscos/testes; HC-014 prepara documentação, HC-015 integra e HC-016 publica.

## Instruções permanentes para novos chats

Começar por este índice e o contrato do domínio afetado. Confirmar repositório, ref, SHA, estado local e ambiente, sem imprimir credenciais. Decisões aprovadas definem requisitos; código versionado demonstra implementação; catálogo efetivo do banco e deployment exigem verificação independente. Classificar requisito, hipótese, implementação, relato, teste sintético, runtime e homologação. O evento de setembro está cancelado e vendas encerradas; preservar acervo e comunidade, privacidade e moderação. Não reabrir vendas, reembolsos, notificações ou transações por inferência. Preservar tag v1.0.0, toolchain local e arquivos gerados: atualizar a fonte e regenerar quando autorizado, nunca editar generated manualmente. Consultar a gestão privada por IDs; não incluir dados pessoais, segredos ou riscos inéditos na documentação pública.

### Abertura de frente

> Frente: [objetivo]. Ler este índice, domínio, contratos e runbooks pertinentes. Delimitar fonte, SHA, escopo, divergências, riscos, critérios de aceite e autorização. Manter decisões de cancelamento e integridade financeira.

### Encerramento de frente

> Conferir diff, evidências e testes realmente executados, atualizar documentos responsáveis e roadmap, preservar originais e decisões históricas. Separar preparação documental, adoção na main, publicação e homologação. Registrar pendências, riscos e próxima ação na gestão oficial. Não criar novo guia mestre redundante.

## Integração documental sem publicação — 30/11/2026

A regra temporária `git.deploymentEnabled.main: false` em `vercel.json` prepara a adoção documental na main sem deployment automático, seguindo a mesma estratégia dos demais projetos vinculados. Remover apenas essa entrada na próxima release técnica autorizada, após QA, rollback e revisão dos gatilhos. Preservar a proteção da main e o check obrigatório `PR gate`; não forjar status, reduzir requisitos ou acionar workflows de produção, pagamentos, notificações, migrations ou recuperação para fins documentais. O PR gate exige resultado efetivo no SHA candidato. Antes do merge conferir o status e o mecanismo de não publicação; usar mensagem de merge com `[skip ci]` para evitar workflows automáticos de push e conferir os resultados após integração. A adoção documental não autoriza homologação nem reativação de recursos.
