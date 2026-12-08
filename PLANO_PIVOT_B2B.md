# ZapScript — Plano de Pivô: B2B-only, Meta oficial e Omnichannel para Governos

Status: **proposta (planejamento)**. Data: 2026-12-08. Branch: `claude/determined-heisenberg-be16ih`.
ADR relacionado: [`docs/adr/0001-team-vira-organizacao.md`](docs/adr/0001-team-vira-organizacao.md).

> **Convenção deste documento.** Fatos externos (Meta, preços, compras públicas) foram levantados
> em 2026-12-08 por pesquisa e **precisam ser reconfirmados na fonte oficial antes de qualquer
> decisão contratual**. Números de preço e custo marcados como *hipótese* são pontos de partida
> para calibrar com o custo medido (`AiUsageLog`, `docker stats`), não propostas finais.
> A infra de produção descrita em `CLAUDE.md` (Vultr + Vercel + Supabase) continua valendo.

---

## 1. Estratégia em uma frase

Construir um **inbox omnichannel multi-tenant, oficial (Meta Cloud API) e sem Baileys**.
Começar vendendo para **empresas (B2B privado)**, usar esses clientes como prova técnica e
comercial (atestados de capacidade técnica), e entrar em **governo como vertical do B2B** com
um pacote de conformidade. O WhatsApp é o canal 1; o inbox nasce agnóstico de canal.

Por que governo não é o ponto de partida:

1. A Meta exige **aprovação prévia, caso a caso**, para cada órgão (§3).
2. Como Tech Provider, o cliente cadastra **cartão próprio** na Meta; órgão público paga por empenho (§2).
3. Compra pública pede **atestados de capacidade técnica**, que só existem depois de clientes reais.

---

## 2. Autorização oficial da Meta

### 2.1 Nível de parceria

| | **Tech Provider** | **Solution Partner (BSP)** |
|---|---|---|
| Como obter | App Review, sem custo | Processo longo, com requisitos de volume |
| Cobrança da Meta | Cliente cadastra o próprio cartão; a Meta cobra o uso direto dele. Você cobra só o software. | Linha de crédito: você fatura o cliente |
| Risco financeiro | Nenhum (não adianta custo de mensagens) | Você adianta o custo |
| Serve para governo? | Só se o órgão puder cadastrar cartão (obstáculo) | Sim (fatura/empenho) |

**Decisão proposta:** começar como **Tech Provider** (R$0 de capital). Para governo, escolher entre:

- operar sobre um **BSP existente** (360dialog, Gupshup, Zenvia, Blip) para usar a linha de crédito dele; ou
- evoluir para **Tech Partner / Solution Partner** quando houver volume.

**Pendência:** confirmar com a Meta ou com um BSP como um órgão paga sem cartão. Não há outra
opção documentada nas fontes consultadas.

### 2.2 Passos para virar Tech Provider

1. **Meta Business Portfolio** da FOX Tecnologia com **Business Verification** (nome, endereço,
   telefone, e-mail e site coerentes entre si; documentos do CNPJ se a Meta não localizar o negócio).
2. App Meta com caso de uso WhatsApp em modo **Live**: ícone, política de privacidade, categoria.
3. **App Review** com acesso avançado a `whatsapp_business_messaging` e
   `whatsapp_business_management`, mais 2 vídeos: (a) mensagem criada no seu app e recebida no
   WhatsApp; (b) criação de template pelo seu app.
4. **Webhooks** configurados e **Embedded Signup** em produção.
5. O **Embedded Signup v2 será descontinuado em 15/10/2026** segundo a Meta: implementar direto o
   **v4** e verificar qual versão o repo usa (`apps/api/src/routes/meta-embedded.ts`, `META_GRAPH_VERSION`).
6. O número deve ser registrado em até 14 dias após o Embedded Signup, senão o cliente repete o fluxo.

### 2.3 O que já existe no repo (reaproveitar)

| Ativo | Onde | Estado / ajuste necessário |
|---|---|---|
| Embedded Signup (troca de `code` por token, token criptografado) | `apps/api/src/routes/meta-embedded.ts` | Comentário diz "usado apenas para App Review" e cita Render (desativado). Promover a fluxo de produção. |
| Webhook oficial com `x-hub-signature-256` | `apps/api/src/routes/whatsapp-webhook.ts` | Só **avisa** quando o segredo não está configurado. Para B2B deve **falhar fechado**. |
| Templates (listar/criar/apagar) | `apps/api/src/services/meta-templates.ts` | Reaproveitar |
| Envio multi-tenant na Cloud API | `apps/api/src/services/meta-messages.ts` (cópia em `apps/worker`) | Reaproveitar |
| Log de entrada/saída com dedupe por `wamid` | `InboundMessage`, `OutboundMessage` | Reaproveitar |
| Tier de limite e qualidade do número | `WhatsappNumber.metaMessagingLimitTier`, `metaQualityRating` | Reaproveitar |
| Times, papéis, Tarefas, CRM, API keys, telemetria de IA | `Team`, `TeamMember`, `Task`, `CrmContact`, `ApiKey`, `AiUsageLog` | Base da organização (ver ADR 0001) |
| Checklist de App Review | `docs/META-APP-REVIEW-CHECKLIST.md` | Ponto de partida |

---

## 3. Governo: restrições que desenham o produto

Fonte principal: documentação da 360dialog sobre a política da Meta. **Reconfirmar na política oficial.**

- **Permitido:** entidades governamentais, ONGs e organizações comunitárias.
- **Proibido:** polícia, forças armadas, inteligência, **serviços de emergência (incluindo hospitais)**,
  partidos, políticos e campanhas. Saúde pública é zona cinzenta: validar caso a caso antes de vender.
- **Aprovação prévia da Meta por órgão**, antes de criar a conta; a aprovação não garante o onboarding.
  Cada prefeitura é uma conta WhatsApp própria, sob o CNPJ dela. Onboarding é **assistido**, não autoatendimento.
- Verificação **clássica** do negócio (a feita por parceiro não vale para governo) e **site próprio com SSL**.
- Prazo típico: **3 a 5 semanas**.
- Número institucional costuma ter **assinatura Premium** (a 360dialog cita €99/US$119 por mês por
  número; é preço de um BSP — confirmar o que a Meta cobra).
- **Sem propaganda, campanha política ou coleta de dados de eleitor.** Sobra *utilidade* (protocolo,
  agendamento, resultado) e *atendimento*. O módulo Campanhas não se aplica a governo.
- Fora da janela de 24h só vale **template aprovado**; automação exige **escalonamento claro para humano**.

### 3.1 IA em governo

A Meta proíbe chatbots de IA de propósito geral na API (vigência anunciada: 15/01/2026); IA de
atendimento específica do negócio segue permitida. Para governo: IA restrita à carta de serviços e a
um catálogo curado, **repasse humano obrigatório**, nunca inventar prazo ou direito. Conferir o texto
atual dos termos.

### 3.2 Compras públicas e conformidade

- **Lei 14.133/2021.** Conferir limites atuais de dispensa por valor (mudam anualmente).
- **Atestados de capacidade técnica** são o gargalo inicial; vêm dos clientes privados.
- Estudos técnicos preliminares públicos de omnichannel (ex.: DETRAN-RJ) servem de **gabarito de requisitos**.
- **LGPD:** órgão = controlador, ZapScript = operador. DPA, apoio ao RIPD, política de retenção, logs de auditoria.
- **Hospedagem no Brasil** (Vultr São Paulo já atende; confirmar região do Supabase).
- **Acessibilidade** (eMAG/WCAG) no webchat e no painel.
- Compradores agregadores a explorar: **consórcios intermunicipais** e atas de registro de preços.

---

## 4. Inspiração e decisão construir × adotar

| Referência | O que aprender |
|---|---|
| **Chatwoot** (open source, MIT; Rails + Sidekiq + Postgres + Redis) | Modelo de domínio: inbox, conversa, contato, labels, times, respostas prontas, automações. SSO e SLA são pagos. |
| **Take Blip** | Construtor de fluxo, foco enterprise |
| **Zenvia** | Suíte multicanal (SMS, voz, WhatsApp) |
| **Digisac** | Camada própria sobre um BSP; PME brasileira |
| **Gupshup, 360dialog** | Camada BSP; caminho de cobrança para governo |
| **Kommo, respond.io** | CRM dentro da conversa, roteamento |

Não foram encontrados cases públicos desses fornecedores em prefeituras: mapear contratos no
PNCP/ComprasGov e pedir orçamento.

**Decisão proposta:** **construir um inbox fino** sobre o stack atual (Fastify, Next, Prisma, BullMQ),
copiando o modelo de domínio do Chatwoot. Motivo: já existem Atende, Teams, Tarefas, CRM, templates e
o time domina o stack. **Plano B** se o prazo apertar: adotar o Chatwoot como inbox e construir só a
camada de governo (exige análise de licença MIT × diretório enterprise, e custo de operar Ruby).

---

## 5. Produto

### 5.1 MVP (B2B privado)

- Organização com CNPJ, papéis e log de auditoria por organização (ADR 0001; o `AuditLog` atual é só de admin da plataforma).
- Número oficial via Embedded Signup.
- Inbox compartilhado: atribuição, filas, horário de atendimento, respostas rápidas.
- Templates; IA Atende com repasse humano; CRM leve.

### 5.2 Pacote de governo

- **Número de protocolo** por atendimento.
- Filas por secretaria/departamento; SLA por fila; pesquisa de satisfação; relatórios de transparência.
- Webchat embutido no portal, e-mail, Instagram/Messenger (App Review adicional).
- LGPD: consentimento, retenção configurável, anonimização.
- **Instância dedicada** (um stack por órgão grande) como alternativa ao multi-tenant compartilhado.
- Login gov.br para o cidadão (opcional).

### 5.3 Arquitetura-alvo

- Adapter `Channel` por canal; tabelas normalizadas de `Conversation` e `Message` sem dependência de
  WhatsApp. `PLATAFORMA_BASE.md` já diagnostica o acoplamento webhook → transcrição como o problema a extrair.
- Isolamento por organização: `organizationId` em toda consulta, com **Row Level Security** no Postgres
  como segunda barreira.
- Webhook responde 200 e **enfileira** (BullMQ); processamento assíncrono; idempotência por `wamid`.

---

## 6. Execução: mínimo de estrutura e custo

**Custo mensal até a primeira receita (estimativa):** ~US$80–100.

- Vultr existente (~US$33), Supabase Pro (US$25, ao ter cliente pagante), Vercel Pro (US$20/usuário,
  necessário para uso comercial), domínio e e-mail transacional.
- Meta: Business Verification e App Review sem custo; mensagens são pagas pelo cliente.

| Fase | Período | Entregas | Pronto quando |
|---|---|---|---|
| **0. Fundação** | sem 0–2 | Congelar aquisição B2C; Business Verification; política de privacidade e termos B2B; novo site; ICP escolhido | Verificação enviada |
| **1. Meta + núcleo** | sem 2–6 | App Review (vídeos); Embedded Signup v4; webhook fail-closed; `Team` → organização; inbox WhatsApp mínimo | Tech Provider aprovado |
| **2. Design partners** | sem 6–12 | 3–5 clientes B2B pagantes; webchat e e-mail; filas e SLA; primeiros atestados; sunset do Evolution | Receita recorrente + atestados |
| **3. Piloto governo** | mês 3–6 | 1 órgão pequeno (autarquia, câmara, serviço municipal); aprovação Meta de governo; cobrança via BSP; pacote LGPD | 1 contrato assinado |
| **4. Escala governo** | mês 6–12 | Tech/Solution Partner; SSO; ata de registro de preços; consórcios | Pipeline previsível |

Notas:

- **Primeiro vertical B2B:** onde o atendimento por WhatsApp já dói e há comprador claro (clínicas,
  escolas, logística). O site já tem páginas para advogados, dentistas e corretores.
- **Clientes atuais do Evolution/Baileys:** prazo de descontinuação e migração assistida. O
  **Coexistence** (citado na documentação da 360dialog) permite manter o WhatsApp Business no celular e
  conectar a API; **confirmar disponibilidade no Brasil** antes de prometer.

---

## 7. Plano de escala

O gargalo **não é CPU**. 1 milhão de mensagens/mês ≈ 0,4 msg/s em média (≈ 8 msg/s mesmo com pico de
20×). Com a Cloud API não há sessões Baileys vivas em memória. Os gargalos reais são **escrita e
armazenamento no Postgres, mídia, custo de IA e limites da Meta** (tiers de mensagens iniciadas pela
empresa 250 → 1k → 10k → 100k → ilimitado, e qualidade do número).

| Estágio | Gatilho | Mudança | Infra/mês (ordem de grandeza) |
|---|---|---|---|
| **0** | até ~20 orgs, ~200 mil msg/mês | Um servidor com backup; fila BullMQ; webhook responde 200 e enfileira; idempotência por `wamid` | US$80–100 |
| **1** | 20–200 orgs, até ~3 mi msg/mês | Separar API, worker e web; Redis dedicado; Postgres gerenciado com réplica; mídia em object storage; particionar mensagens por mês; limite de taxa por conta WhatsApp; Sentry/Grafana | US$300–800 |
| **2** | 200+ orgs ou governo grande | Autoscale de workers por tamanho da fila; pool de conexões; **instâncias dedicadas** por cliente grande; segunda região; SLO 99,9%; ISO 27001 | US$2–5 mil+ |

Controles desde o dia 1:

- **Orçamento de IA por organização** (usar `AiUsageLog`).
- **Cotas contratuais explícitas** com excedente; sem teto oculto (hoje `PRO_AUDIO_CAP`).
- **Isolamento por organização** + RLS.
- Retenção e arquivamento de mídia por contrato.

### 7.1 Preço (hipótese a calibrar)

| Porte | Perfil | Hipótese de mensalidade |
|---|---|---|
| Pequeno (município até ~20 mil hab., câmara, autarquia) | ~5 atendentes, 1 número, WhatsApp + webchat | R$1,5–3 mil |
| Médio (20–100 mil hab.) | ~20 atendentes, ~3 números, + e-mail e Instagram | R$6–12 mil |
| Grande / estado | 100+ atendentes, 10+ números | Sob proposta; instância dedicada |

Custo de mensagem Meta (BRL, fonte de terceiros; **confirmar na tabela oficial**): marketing ~R$0,32,
utilidade/autenticação ~R$0,035. Mensagens de serviço dentro da janela de 24h são gratuitas. Meta fatura
em BRL via Facebook Brasil desde 01/07/2026 (contas antigas migram até 30/06/2027).

---

## 8. Riscos

| Risco | Mitigação |
|---|---|
| App Review reprovado (vídeo, política de privacidade, dados do negócio divergentes) | Ensaiar com o checklist da Meta; dados do CNPJ idênticos em todos os cadastros |
| Governo reprovado pela Meta | Escalar pelo contato de políticas públicas via BSP; escolher órgão sem hospital/emergência |
| Cobrança sem cartão em órgão público | Caminho via BSP com linha de crédito; confirmar antes de assinar |
| Ciclo de compra longo e falta de atestados | Piloto pequeno; vender antes para privados |
| Ponto único de falha (um servidor) | Backup, monitoramento e runbook agora; réplica no Estágio 1 |
| Governo como vetor de phishing | Nome de exibição verificado, selo oficial (OBA), política de templates |
| Migração dos clientes do Evolution | Prazo de descontinuação, Coexistence, migração assistida |
| Perda de dados da empresa quando funcionário sai (`onDelete: Cascade` a partir de `User`) | ADR 0001: titularidade pela organização |

---

## 9. Próximas ações

1. Confirmar com a contabilidade CNPJ, endereço e site para a verificação e **iniciar a Business Verification**.
2. Colocar o app Meta em Live com política de privacidade B2B e termos novos.
3. Pedir orçamento e modelo de cobrança de governo a 2 BSPs (360dialog, Gupshup).
4. Escolher o vertical do primeiro B2B e 5 prospects.
5. Código: ADR 0001 (organização), webhook fail-closed, `meta-embedded` para produção com Embedded
   Signup v4, abstração `Channel`.

### Decisões em aberto (do dono do produto)

- Qual o primeiro vertical B2B?
- Aceita depender de um BSP para o caminho de governo até virar Solution Partner?
- Clientes atuais do Evolution: migrar ou descontinuar?

---

## Fontes consultadas (2026-12-08)

- Meta — [Become a Tech Provider](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/get-started-for-tech-providers)
- Meta — [Solution providers overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/overview/)
- Meta — [Embedded Signup](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview/)
- Meta — [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- 360dialog — [WABA for government agencies](https://docs.360dialog.com/docs/waba-for-government-agencies)
- TechCrunch — [WhatsApp bars general-purpose chatbots](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform)
- respond.io — [WhatsApp AI chatbot policy](https://respond.io/blog/whatsapp-ai-chatbot-policy)
- Preços no Brasil (terceiro) — [chatmaxima](https://chatmaxima.com/whatsapp-api-pricing/brazil/)
- Chatwoot — [requisitos de deploy](https://developers.chatwoot.com/self-hosted/deployment/requirements)
- Digisac — [Digisac vs. Blip](https://digisac.com.br/blog/blip)
- [Lei 14.133 (texto atualizado)](https://www2.camara.leg.br/legin/fed/lei/2021/lei-14133-1-abril-2021-791222-normaatualizada-pl.pdf)
