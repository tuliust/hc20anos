---
status: canonical
owner: tuliust
last_verified: 2026-11-30
last_verified_commit: a4bb641788b7fcf018058a4c4453d6f0f4814f0c
source_files:
  - docs/30-contratos/release-readiness-pos-v1.0.0.md
  - docs/40-runbooks/checklist-homologacao-final.md
---

# Roadmap — EVENTOHC / PROJETOS 2027

Fotografia de trabalho 30/11/2026; planilha central é controle vivo. Não confundir implementação, release, leitura local e documentação com homologação. O evento de setembro foi cancelado na configuração versionada em 25/09; vendas encerradas e comunidade/acervo permanente. Não inferir novo evento, venda aberta ou autorização para reembolso real.

| Ação | Gate |
|---|---|
| HC-001/003/004/005/006 | acesso, dependências, schema, RLS, Vercel; HC-004/005 bloqueadas na planilha |
| HC-007/008/009 | mapear fluxos e fontes, classificar riscos |
| HC-010 | backup restaurável banco/Auth/Storage/config; Git não é backup de dados |
| HC-011/012 | correções comprovadas e autorizadas |
| HC-013/021/022 | build e testes isolados, financeiro e operação sem transação ou notificação real |
| HC-014 | preparação documental e preservação histórica |
| HC-015/016 | CI aprovada, revisão, merge e publicação controlados; rollback e domínios |
| HC-017/018/019/020 | limpeza após aceite, sincronização local, backup definitivo e encerramento |

## Homologação funcional

- Check-in físico, reuso, contingência câmera/rede e busca autorizada em cenário isolado; iPhone/Safari e Android/Chrome.
- Checkout, webhook, idempotência, valor autoritativo, expiração, QR, transferência, cancelamento, reembolso, worker e entrega; sandbox/fixtures. Sem cobrança ou notificação real. Não reativar WhatsApp removido.
- Reivindicação, externo, avatar, contatos, moderação, mapa e consentimento; verificar escopo de cada papel. Revisar catálogo, CMS e noindex antes de divulgar novo evento.
- Validar backup/restauração, RLS/grants, dependências e configuração sem expor chaves; contratos gerados não equivalem ao banco remoto.

**Governança da Frente 01 (30/11/2026):** consolidar documentação antes da execução técnica ordinária; usar conectores e VS Code manual quando necessário, sem depender de Codex. Não acionar CI/deploy, reativar banco, executar migrations/repair, cobrar, reembolsar, transferir, emitir ingresso, registrar check-in ou enviar comunicação real apenas para documentação. Procedimentos de execução são referências para janela autorizada e ambiente isolado; conferir gates vigentes antes de operar.

[Histórico](historico/README.md), [runbooks](40-runbooks/README.md), [continuidade](00-visao-geral/continuidade.md).

## Checkpoint organizacional — 08/12/2026

A main anterior a este complemento foi conferida em `1627f4b`, com produção preservada em `a4bb641` (19 commits atrás naquele corte). A correção do caminho Windows no runbook integra este PR #142; não equivale à nova homologação. Os bundles históricos do corte de 25/11 não comprovam cobertura de `1627f4b`. As duas branches adicionais têm commits exclusivos e devem permanecer preservadas. EventoHC permanece inativo. A autorização de 08/12 permite exclusivamente CI documental e integração segura, sem deploy de produção, reativação do banco ou transações. Não tratar o smoke histórico de produção com falhas como aceite. [Issue #141](https://github.com/tuliust/hc20anos/issues/141#issuecomment-7527552292).

## Fechamento organizacional — 10/12/2026

Este checkpoint complementa e prevalece sobre pendências organizacionais datadas de 08/12. O corte refere-se à auditoria Windows, não a um novo deploy.

- Fast-forward local `1627f4b` → `a20d3bb` concluído. HEAD alinhado, configuração local não versionada preservada; o status de proteção da árvore de trabalho não significa divergência Git.
- Um registro de worktree obsoleto removido após validação de metadados e objetos alcançáveis. Um worktree principal mantido, refs inalteradas. Dois pares ZIP/manifesto documentais arquivados com hashes conferidos.
- Nenhum bundle localizado na varredura local; históricos remotos confirmados por metadados. Cobertura Git de `a20d3bb` não comprovada.
- No corte remoto anterior, Documentation safety passou, Production smoke falhou em seis cenários (run 48143793934); a causa raiz não foi demonstrada. Não confundir integração documental com homologação. Banco inativo e capacidade da conta são restrições independentes; não reativar ou publicar por conveniência.
- Novos bundles não autorizados nesta etapa. Preservar backups existentes e arquivos únicos. Não publicar nem alterar dados ou configuração apenas para integrar documentação.
