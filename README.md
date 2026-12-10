# HC 20 Anos — EVENTOHC

Plataforma da Turma 2006 do Colégio Henrique Castriciano, originalmente criada para o reencontro de 20 anos. Após o cancelamento do evento em 25/09/2026, o produto foi convertido em comunidade e acervo permanente; o domínio financeiro permanece para histórico, auditoria e reembolsos. Novas vendas encerradas na configuração versionada.

**Referência documental:** [docs/README.md](docs/README.md). O [índice técnico](docs/index.md) permanece catálogo detalhado de contratos e runbooks, não segundo guia mestre.

## Identidade e retomada

- Repositório tuliust/hc20anos; baseline de código a4bb641788b7fcf018058a4c4453d6f0f4814f0c.
- Produção de referência https://www.hc20anos.com.br; Supabase original tjnqqsbwgjcdzcxykyif; não recriar ou substituir por mocks.
- Windows: pasta existente hc20anos, Node **22.23.2**, npm **10.9.8**, Vite **6.4.3**. Preservar Node 24 global e arquivos locais.

```powershell
git status --short --branch
git fetch --no-prune --no-prune-tags origin
git rev-list --left-right --count main...origin/main
node --version
npm.cmd --version
npm.cmd run audit:reproducibility
```

[Desenvolvimento local](docs/40-runbooks/desenvolvimento-local.md); [continuidade](docs/00-visao-geral/continuidade.md) diferencia evidências de novembro de homologação pendente.

## Documentação por responsabilidade

[Produto](docs/00-visao-geral/produto.md) · [Arquitetura](docs/00-visao-geral/arquitetura.md) · [Design](docs/DESIGN_SYSTEM.md) · [Domínios](docs/10-dominios/README.md) · [Contratos gerados](docs/30-contratos/README.md) · [Operação](docs/40-runbooks/README.md) · [Roadmap](docs/ROADMAP.md) · [Governança](docs/50-governanca/politica-de-documentacao.md) · [Histórico](docs/historico/README.md).

**Governança da Frente 01 (30/11/2026):** consolidar documentação antes da execução técnica ordinária; usar conectores e VS Code manual quando necessário, sem depender de Codex. Não acionar CI/deploy, reativar banco, executar migrations/repair, cobrar, reembolsar, transferir, emitir ingresso, registrar check-in ou enviar comunicação real apenas para documentação. Procedimentos de execução são referências para janela autorizada e ambiente isolado; conferir gates vigentes antes de operar.

Não alterar contratos generated manualmente, migrations históricas, tag v1.0.0, branches ou produção apenas para concluir documentação. [Instruções para agentes](guidelines/Guidelines.md) e [auditoria](AUDITORIA_E_MAPA.md).

## Ciclo reduzido PROJETOS 2027 — checkpoint 05/12/2026

[Plano operacional vigente](https://github.com/tuliust/projetos2027-automation/blob/main/RETOMADA.md). Instalação, reprodutibilidade, build e 5 testes de transformação aprovados na base c358935; typecheck Windows corrigido em 8c6ef07. Candidato final: dependências de segurança e override escopado de tar 8.1.3 no Tailwind oxide; audit completo zero em sandbox lockfile-only. Revalidar com Node 22.23.2 e npm 10.9.8 exatos: npm ci, auditorias, reprodutibilidade, typecheck, testes e build; mudança maior de tar exige teste. Supabase inativo; manter acervo, histórico financeiro e vendas encerradas, sem transações ou reativação. Main e produção preservadas. Não publicar antes do aceite.

## Atualização focal — 10/12/2026

EventoHC está `ACTIVE_HEALTHY` após transferência realizada pelo titular para a conexão `hc20anos`, preservando a ref `tjnqqsbwgjcdzcxykyif`. URL canônica: `https://tjnqqsbwgjcdzcxykyif.supabase.co`. O smoke de produção foi reexecutado e aprovado 6/6. Consulte o [estado de continuidade](docs/00-visao-geral/continuidade.md) e o [contrato de ambiente](docs/30-contratos/variaveis-de-ambiente.md). Vendas permanecem encerradas; não trocar chaves nem republicar somente pela transferência.
