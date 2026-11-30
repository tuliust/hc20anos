---
status: canonical
owner: tuliust
last_verified: 2026-07-26
last_verified_commit: c6966d9e73253c93c6ac719bc94a6a659f9dead4
source_files:
  - src/lib/currentTicketCatalog.ts
  - src/lib/publicTicketCatalog.ts
  - src/app/PublicTicketsCatalogMount.tsx
  - src/ticketsCatalogLayoutEnhancements.ts
  - supabase/migrations/20260725000001_admin_ticket_lots_source_of_truth.sql
  - supabase/migrations/20260726040000_three_ticket_product_model.sql
  - tests/e2e/ticket-catalog-source-of-truth.spec.ts
  - supabase/tests/admin_ticket_lots_source_of_truth.sql
  - supabase/tests/ticket_product_model.sql
---

# Produtos, lotes e catálogo de ingressos

## Objetivo

Definir a origem e as regras do catálogo comercial apresentado na home, na página de ingressos, no checkout e na administração.

## Fonte de verdade

O catálogo vigente é derivado do banco, por RPC e estruturas do lote ativo. Nomes, descrições, preços e disponibilidade não devem ser duplicados como valores fixos em componentes públicos.

O frontend pode normalizar e agrupar a resposta para apresentação, mas não pode inventar preços nem decidir qual lote está vigente.

## Modelo comercial — decisão de setembro, não oferta atual

O modelo de três produtos de 26/07 foi sucedido pelo lote `single` e produto comercial `simple` (Ingresso), introduzidos pelas migrations `20260916032403_production_readiness_single_ticket_20260916.sql` e `20260916032738_fix_single_ticket_checkout_price_20260916.sql`. As RPCs de catálogo filtram o produto simple; preços por participante são calculados no servidor. Na configuração histórica de setembro: adulto/cônjuge R$ 120, criança até 8 anos gratuita, 9–12 R$ 60, 13+ integral. Não tratar valores, datas ou vendas de setembro como oferta atual. Conferir migrations posteriores, catálogo efetivo e elegibilidade antes de operar. Outros produtos/pacotes são compatibilidade histórica; tipo de participante externo não implica produto separado.

Em 25/09 a migration `20260925125143_cancelled_event_community_site.sql` definiu `event_status=cancelled` e `sales_status=closed`: **não há venda a reabrir** nesta revisão. O modelo de setembro é histórico e só pode ser testado em sandbox. A fonte de verdade comercial é o banco e as regras da RPC de checkout; nunca confiar em preço do navegador.

## Lotes

Um lote define a janela comercial e os preços disponíveis em determinado período.

O banco deve decidir:

- lote vigente;
- data de início e término;
- status de venda;
- preço de cada produto;
- disponibilidade e eventuais limites;
- dados usados pela administração e pelo checkout.

Se não houver lote ativo, o catálogo deve apresentar indisponibilidade explícita. O frontend não deve selecionar um lote anterior como fallback silencioso.

## RPC de catálogo

A RPC de catálogo público deve retornar apenas informações necessárias para a experiência pública, sem expor campos administrativos ou financeiros internos.

A resposta precisa permitir que home e página de ingressos apresentem a mesma combinação de:

- código do produto;
- nome;
- descrição;
- preço vigente;
- lote vigente;
- status ou disponibilidade;
- metadados estritamente necessários à composição visual.

## Normalização no frontend

`currentTicketCatalog.ts` e `publicTicketCatalog.ts` convertem a resposta do banco para o formato usado pela interface.

A normalização pode:

- ordenar somente as opções retornadas pelo catálogo;
- adaptar valores nulos;
- inferir código somente para compatibilidade controlada;
- preparar texto de preço e metadados visuais.

A normalização não pode:

- recalcular preço;
- substituir produto indisponível por mock;
- usar nome como autoridade quando `product_code` estiver disponível;
- alterar composição comercial;
- liberar checkout de produto que o banco rejeita.

## Consistência entre páginas

A home e `/ingressos` devem consumir a mesma fonte. O teste `ticket-catalog-source-of-truth.spec.ts` verifica que lote, nomes e preços permanecem coerentes entre as duas experiências.

Mudanças no catálogo devem validar também o checkout, pois a apresentação pública e a criação do pedido dependem do mesmo código de produto.

## Administração

O painel administrativo pode editar lotes e preços por meio de RPCs ou operações autorizadas. A interface administrativa deve:

- mostrar qual lote está vigente;
- impedir sobreposição ou inconsistência conforme as constraints;
- diferenciar produto ativo de estrutura legada;
- não gravar preço diretamente em múltiplos lugares;
- confirmar alterações comerciais sensíveis;
- manter auditoria quando aplicável.

## Relação com checkout

O checkout envia `product_code`, participantes e extras. O backend identifica o lote ativo e calcula o valor no banco.

O preço exibido no navegador é informativo. A autoridade financeira é a RPC `create_checkout_order` executada no backend.

Consulte [`checkout-e-pagamentos.md`](./checkout-e-pagamentos.md).

## Regras de composição — histórico comercial

A configuração de 16–17/09 usa `simple` com participantes `alumni`, `spouse` e `child`, composição e preço calculados pela RPC. O registro externo vinculado pode comprar como titular e incluir acompanhantes conforme migration `20260917160137_external_checkout_companions_hc09.sql`; não reintroduzir aprovação legada por patrocinador nem tratar `external_guest` como produto separado. Exigir sessão e dados exigidos pela regra vigente, limite de cônjuge, data de nascimento válida de criança e consentimentos. Conferir RPC final e código em ambiente isolado; novas vendas estão encerradas.

## Erros esperados

- `no_active_lot`;
- `invalid_primary_product`;
- `unsupported_primary_product`;
- `alumni_registration_required`;
- `simple_package_invalid_composition`;
- códigos de composição de pacotes legados permanecem inventariados para compatibilidade, não são cenário comercial vigente;
- erros de data ou maioridade de participante;
- `extras_not_supported`, quando itens adicionais não fizerem parte do modelo vigente.

O inventário completo está em [`../30-contratos/codigos-de-erro.md`](../30-contratos/codigos-de-erro.md).

## Testes mínimos

```bash
npm run test:e2e -- tests/e2e/ticket-catalog-source-of-truth.spec.ts
```

No replay do banco, executar os testes SQL relacionados ao catálogo e ao modelo de produtos.

Cenários:

- home e ingressos apresentam o mesmo lote;
- preços coincidem;
- nenhum produto é vendável quando vendas fechadas; no cenário sintético de lote único, apenas `simple` está disponível;
- lote inativo não é selecionado;
- ausência de lote produz estado explícito;
- produto legado não inicia checkout;
- alteração administrativa é refletida sem mudança de código;
- backend rejeita composição incompatível mesmo que o frontend seja manipulado.

## Dívidas conhecidas

- Há lógica de compatibilidade que infere códigos por nomes antigos; ela deve ser removida quando o banco estiver integralmente normalizado.
- O catálogo é instalado também por mounts e enhancements; regressões visuais devem ser validadas em runtime.
- O contrato automático da RPC ainda precisa ser gerado após replay das migrations.
