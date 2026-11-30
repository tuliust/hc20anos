# Auditoria e mapa de consolidação — EVENTOHC

30/11/2026. Baseline main a4bb641788b7fcf018058a4c4453d6f0f4814f0c; branch documental original afddd87f1e293e03fd941db5f2f9cd96ac3e82fa; continuidade da0776201348ab11062884d469087221c014a260. Escopo HC-008/014. Repositório público: nenhum original privado do Drive publicado. 109 Markdown na main, três branches inventariadas, 111 objetos Markdown únicos arquivados, 864750 bytes. [Manifesto Git](docs/historico/MANIFESTO_GIT_BLOBS.tsv). 

## Correspondência

| Fonte | Destino / tratamento |
|---|---|
| README e docs/index | [README](README.md), [índice](docs/README.md); catálogo técnico preservado |
| Produto, glossário, arquitetura, mapa, precedência | docs/00-visao-geral; produto e continuidade atualizados |
| Domínios funcionais | docs/10-dominios; mutirão acrescentado, catálogo, checkout e notificações corrigidos |
| DESIGN_SYSTEM e DESIGN_TOKENS | [design](docs/DESIGN_SYSTEM.md); tokens absorvidos, referência antiga redirecionada; draft |
| ROADMAP original | [roadmap](docs/ROADMAP.md); original arquivado |
| Generated, ADRs e runbooks | paths preservados para audit:docs e geradores; retomada e notificações atualizadas |
| Guias de julho depreciados, mercado-pago e schema inicial | históricos/deprecated por referências de supersedes; não são contratos vigentes |
| Continuidade 23/11 e stub documental | original preservado, [continuidade](docs/00-visao-geral/continuidade.md) e índice |
| Três consolidações do Drive de 20–21/09 | leitura dirigida de estrutura, produto, mutirão, venda, identidade e operação; originais privados permanecem na origem |

## Contradições resolvidas

- Julho descrevia três produtos; migrations 16/09 implementaram lote single/produto simple e preço por participante; 17/09 incluiu acompanhantes de externo elegível. Em 25/09 a migration cancelou o evento, fechou vendas e converteu site em comunidade/acervo permanente. Não reabrir venda, nem tratar valores históricos como oferta atual.
- A migration de 25/09 prepara reembolso administrativo integral auditável sem acionar o provedor; processamento permanece em refund-processor. Não presumir reembolsos concluídos.
- Em 26/09, fotos, memórias e enquetes válidas passaram a publicação direta; 29/09 comentários diretos em fotos aprovadas. Estados de ocultação, marcações, remoções e controles de privacidade permanecem.
- Em 27–29/09, consulta por token limitada a payment_status; diretório/people/bio minimizados, revisão de claims/disputas via RPC e proteção de identidade/registro de auditoria. Código versionado não confirma estado remoto.
- WhatsApp desabilitado em 20–21/09 foi removido em 22/09; worker atual usa Resend. Não reativar.
- /buscar preserva contribuição pública, mas migration 27/09 substituiu privacidade: diretório minimizado, gestão privada, proteção contra sobrescrita e rate limit.
- Toolchain Node 22.23.2/npm 10.9.8/Vite 6.4.3 confirmado no package.json. Preservar Node global e arquivos locais.
- Leitura estática e evidência de novembro não equivalem à homologação. Runbooks e geradores não executados nesta intervenção.

## Limites

**Governança da Frente 01 (30/11/2026):** consolidar documentação antes da execução técnica ordinária; usar conectores e VS Code manual quando necessário, sem depender de Codex. Não acionar CI/deploy, reativar banco, executar migrations/repair, cobrar, reembolsar, transferir, emitir ingresso, registrar check-in ou enviar comunicação real apenas para documentação. Procedimentos de execução são referências para janela autorizada e ambiente isolado; conferir gates vigentes antes de operar. HC-015 depende de gates do checklist, HC-016 de publicação controlada. Revisão dirigida aos conteúdos modificados e fontes de maior impacto, não certificação semântica integral dos 109 arquivos nem leitura dos backups compactados privados. A pasta de backups contém bundles, manifesto e ZIP de laboratório. Originais preservados por hash de objeto Git e [manifesto SHA-256](docs/historico/MANIFESTO_SHA256.txt) completo (111/111). Cada tamanho e SHA-1 do objeto Git foram recalculados a partir dos bytes retornados pela referência original e coincidiram com o inventário; o SHA-256 foi calculado dos mesmos bytes, sem divergências. A árvore das cópias foi conferida por igualdade do blob. Critério de preparação HC-008/014 atendido: inventário, organização temática, revisão dirigida, preservação, manifesto e inspeção das referências. A adoção na main pertence a HC-015.

A revisão transversal recuperou as decisões posteriores a 21/09 e atualizou as áreas diretamente responsáveis, sem alterar generated, schema, código ou automação. Documentos antigos de release/QA são baselines datadas; os procedimentos de compra/entrada são referência para testes sintéticos, não autorização de novo evento.

## Conferência final

Inspeção por conectores de 111 documentos Markdown (incluindo índices, guias, históricos e generated): 303 referências locais por destino de arquivo, sem caminhos ausentes; referências de metadados também conferidas. A análise semântica dirigida priorizou contratos de maior impacto e contradições identificadas na varredura. Não foram executados npm run audit:docs, geradores, testes, CI ou verificações de âncoras e URLs externas. Não é homologação funcional, financeira ou do ambiente remoto. A preservação de caminhos referenciados evita quebrar geradores e dependências de auditoria.

## Complemento de aderência ao modelo SuaFamilia — 30/11/2026

Estrutura especializada preservada: visão geral, domínios, contratos gerados, runbooks, ADRs e acervo histórico. Não reduzir artificialmente a nove arquivos nem renomear caminhos utilizados por auditoria e geradores. Atualizadas governança desta frente e instruções permanentes/modelos de chat; o antigo template de guidelines continua por SHA. 111 originais e manifesto não foram alterados; não alegar nova verificação de bytes nesta intervenção. A PR #138 estava aberta, mergeable=true, mergeable_state=blocked e main protegida na consulta anterior ao complemento. Não contornar ruleset nem declarar merge. Os 20 workflows versionados foram inventariados quanto aos gatilhos; o complemento usa skip ci e proteção Vercel exclusiva da branch documental. Não alterar workflows, produção, banco ou contratos gerados.
