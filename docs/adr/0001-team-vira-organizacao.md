# ADR 0001 — `Team` vira a organização (tenant B2B)

- **Status:** proposto
- **Data:** 2026-12-08
- **Contexto de negócio:** [`PLANO_PIVOT_B2B.md`](../../PLANO_PIVOT_B2B.md)

## Contexto

Hoje o tenant do ZapScript é o **`User`**. Quase todo modelo tem `userId` (números, transcrições, CRM,
assinatura, conversas do Atende). `Team` é uma camada fina por cima, usada em poucos pontos:

- `TeamMember.userId` é `@unique`: uma pessoa só pertence a **um** time. Consultor ou agência que atende
  duas empresas não cabe.
- Só 9 arquivos em `apps/api/src` usam `resolveTeamScope` / `requireModuleShared`; 28 usam `req.user.sub`
  direto. O padrão `ownerId` (dono dos dados) já existe, mas não é universal.
- `Subscription.userId` é `@unique`: a assinatura pertence a uma pessoa, não a uma empresa.
- `WhatsappNumber.userId` com `onDelete: Cascade`: **se o funcionário dono do número sai e a conta é
  apagada, a empresa perde números, histórico e CRM.** São 79 `onDelete: Cascade` no schema, quase todos
  partindo de `User`.
- `User.document` aceita CPF; não existe CNPJ de empresa como entidade.

Para B2B (e governo) isso é inadequado: a empresa precisa ser dona dos dados e do número, com
membros entrando e saindo.

## Decisão

Promover **`Team` a `Organization`** (renomear apenas se compensar; o nome do modelo é secundário) e
tornar a organização a âncora de titularidade, **sem reescrever tudo de uma vez**.

### Escopo da Fase 1 (incremental, reversível)

1. **Campos novos em `Team`:** `cnpj` (único, validado), `razaoSocial`, `status` (`active`|`suspended`),
   `billingEmail`, `kind` (`private`|`government`).
2. **Assinatura e módulos na organização:** `Subscription` e `Entitlement` passam a poder referenciar o
   time (o dono continua como âncora de cobrança, reaproveitando o padrão `ownerId`).
3. **Titularidade de números:** `WhatsappNumber` ganha `teamId`; `userId` vira "quem conectou".
   O `onDelete` de `User → WhatsappNumber/dados do time` deixa de ser `Cascade`: ao desativar um membro,
   os dados ficam e podem ser **reatribuídos** a outro admin.
4. **Multi-empresa:** remover o `@unique` de `TeamMember.userId` e introduzir "organização ativa" na sessão
   (claim no JWT ou cabeçalho validado), com a constraint `@@unique([teamId, userId])`.
5. **Papéis:** manter `owner > admin > manager > agent`; acrescentar `billing` (vê e paga fatura, sem
   acesso a conversas).
6. **Auditoria:** registrar ações sensíveis por organização (convite, remoção de membro,
   conexão/desconexão de número, exportação de dados). O `AuditLog` atual é voltado ao admin da
   plataforma (`adminId`, `targetUserId`); precisa ganhar `teamId` e um autor que pode ser membro
   da organização, ou ser criado um log de organização à parte.
7. **Isolamento:** `organizationId` obrigatório em toda consulta de dados de conversa; **Row Level
   Security** no Postgres como segunda barreira (testes de isolamento entre organizações no CI).
8. **Cadastro B2B:** CNPJ obrigatório, com validação dos dígitos e consulta de situação cadastral;
   CPF deixa de ser aceito para novas contas.

### Fora do escopo agora

- SSO (Google/Microsoft), subcontas para agências e instâncias dedicadas: só quando um cliente pedir.
- Reescrever as 28 rotas que usam `req.user.sub`: migrar por módulo, começando por números, Atende e
  inbox, via `resolveTeamScope`.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Criar entidade `Organization` nova e abandonar `Team` | Duplica papéis, convites e o `teamScope` existente |
| Manter o `User` como tenant e usar só `ownerId` | Não resolve multi-empresa nem a perda de dados na saída do membro |
| Banco/instância por cliente desde o início | Custo e operação altos demais para o estágio 0; reservar para governo grande (silo) |
| Adotar Chatwoot (contas/inboxes prontos) | Troca de stack (Rails) e de modelo de dados; plano B apenas |

## Consequências

- **Positivas:** empresa é dona dos dados; funcionário pode sair sem perda; base para papéis, SLA,
  auditoria e faturamento por CNPJ; reaproveita `teamScope`, `Task`, CRM e `ApiKey`.
- **Negativas / custos:** migração de dados (backfill de `teamId` para contas existentes, em que
  cada usuário sem time ganha uma organização pessoal); revisão de ~28 rotas; testes de isolamento.
- **Riscos:** vazamento entre organizações se uma rota esquecer o escopo. Mitigação: RLS + testes de
  isolamento no CI + revisão de `req.user.sub` por módulo.

## Plano de migração (resumo)

1. Migration aditiva (campos novos nulos) → backfill de uma organização por usuário existente →
   preencher `teamId` em `WhatsappNumber`/`Subscription` → só então endurecer as constraints.
2. Duas deploys: (a) esquema + backfill sem mudar comportamento; (b) rotas passam a usar o escopo da
   organização, por módulo, atrás de uma flag.
3. Lembrar do `CLAUDE.md`: `prisma migrate deploy` roda no start da API, e a Vercel e o `ops.yml` têm
   gate de CI; mudanças de dependência atualizam `pnpm-lock.yaml` **e** `package-lock.json`.

## Perguntas em aberto

- A assinatura passa para o time de imediato ou apenas o `ownerId` continua como âncora na Fase 1?
- Contas B2C atuais: migrar para organização pessoal (CNPJ nulo, `kind=private`) ou descontinuar?
- Em governo, `kind=government` altera o modelo de cobrança (empenho/fatura via BSP)? Ver o plano, §2.1.
