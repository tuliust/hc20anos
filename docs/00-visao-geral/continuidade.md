---
status: canonical
owner: tuliust
last_verified: 2026-11-30
last_verified_commit: a4bb641788b7fcf018058a4c4453d6f0f4814f0c
source_files:
  - package.json
  - scripts/check-reproducibility.mjs
  - docs/40-runbooks/desenvolvimento-local.md
---

# Continuidade e estado de referência

Fotografia de 23/11/2026: main e Windows alinhados em a4bb641788b7fcf018058a4c4453d6f0f4814f0c (0/0); deployment Vercel dpl_HaELDSdtP4zu3GJ1boCmSx7w8Nmj reportado READY e associado ao mesmo SHA; Supabase original tjnqqsbwgjcdzcxykyif na região sa-east-1, 180 migrations reconciliadas por versão. O responsável confirmou Node portátil 22.23.2/npm 10.9.8, reprodutibilidade, build Vite 6.4.3, navegação pública/login administrativo/leitura de dados reais local. Não implica homologação de produção, pagamentos, reembolsos, transferências, emissão, notificações, check-in ou autorização. Estado remoto Supabase sujeito aos bloqueios do checklist; não reativar.

O evento foi cancelado na migration de 25/09, com vendas encerradas e continuidade como comunidade/acervo; a situação financeira real requer auditoria independente. Não reabrir vendas. Retomar pelo [runbook local](../40-runbooks/desenvolvimento-local.md); domínio https://www.hc20anos.com.br. Preservar tag v1.0.0, main, Vercel e Supabase original. [Versão histórica integral](https://github.com/tuliust/hc20anos/blob/da0776201348ab11062884d469087221c014a260/docs/STATUS_E_CONTINUIDADE.md). **Governança da Frente 01 (30/11/2026):** consolidar documentação antes da execução técnica ordinária; usar conectores e VS Code manual quando necessário, sem depender de Codex. Não acionar CI/deploy, reativar banco, executar migrations/repair, cobrar, reembolsar, transferir, emitir ingresso, registrar check-in ou enviar comunicação real apenas para documentação. Procedimentos de execução são referências para janela autorizada e ambiente isolado; conferir gates vigentes antes de operar.

[Roadmap](../ROADMAP.md) e [checklist de homologação](../40-runbooks/checklist-homologacao-final.md) tratam gates de continuidade.

## Atualização focal — 10/12/2026

O titular transferiu EventoHC para a conexão `hc20anos`; consulta direta confirmou organização ID `kiixzsoeghlosesqytfr`, ref original `tjnqqsbwgjcdzcxykyif`, região `sa-east-1`, PostgreSQL 17, status `ACTIVE_HEALTHY` e URL `https://tjnqqsbwgjcdzcxykyif.supabase.co`. Ledger: 180 migrations consultadas, sem reconciliação integral de dados, schema, Auth ou Storage. Antiga inatividade/associação à Primary são históricas. O smoke [run 48143793934, job 149553755340](https://github.com/tuliust/hc20anos/actions/runs/48143793934/job/149553755340) foi reexecutado: 6/6 aprovados em 23,1 s; nenhum código funcional, chave ou deploy foi alterado nessa intervenção. A associação temporal reforça, mas não prova, a causa raiz histórica. Último Windows comprovado: `a20d3bb0e00ede9c6dd8cd0a9ff97ce3851ad4d0`, 0/0 naquele corte; Node 22.23.2/npm 10.9.8 na sessão, `.codex/` não rastreado preservado. Produção de referência `a4bb641`; vínculo de configuração efetiva não auditado integralmente. Preservar vendas encerradas, PR #143 e registros anteriores. [Issue #141](https://github.com/tuliust/hc20anos/issues/141#issuecomment-7602144060).
