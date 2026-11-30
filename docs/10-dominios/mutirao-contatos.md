---
status: canonical
owner: tuliust
last_verified: 2026-11-30
last_verified_commit: a4bb641788b7fcf018058a4c4453d6f0f4814f0c
source_files:
  - src/app/ContactResearchPage.tsx
  - src/app/ContactResearchPage.css
  - supabase/migrations/20260927120000_contact_research_phase3_privacy.sql
  - supabase/tests/contact_research_phase3_security.sql
  - supabase/tests/contact_research_phase3_runtime.sql
---

# Mutirão de contatos — /buscar

## Fronteira de acesso

Rota pública standalone para colaboração com pesquisa de contatos sem login. Migrations 17/09 introduziram o mutirão; a de 27/09 substituiu o contrato de privacidade. EXECUTE anônimo não implica acesso livre à tabela ou detalhes. `get_contact_research_directory()` retorna diretório limitado; `get_contact_research_private_details()` exige autorização de gestão. `save_contact_research` verifica roster, rate limit e proteção contra sobrescrita. Não ampliar grants para corrigir UX nem revogar em massa só por Advisor.

## Experiência

Selecionar turma/pessoa, preencher telefone, Instagram, e-mail e observações aplicáveis, conferir antes de gravar. Android oferece Contact Picker quando suportado; iPhone usa Atalho e importação por fragmento; desktop entrada manual. Não gravar automaticamente contato importado, não registrar dados pessoais em URLs/logs, limpar fragmento importado. Edição depende de canManage/can_contribute; origem e detalhes são limitados pelo servidor. Não publicar listas privadas.

## QA e limites

Em fixtures isoladas: acesso anônimo, retorno minimizado, detalhes negados ao anônimo e gestor autorizado, sobrescrita indevida, pessoa fora do roster, rate limit, erro controlado, importação manual/Android/iOS com confirmação e descarte. Não escrever na produção. Evidência de setembro não comprova aplicação atual no remoto.
