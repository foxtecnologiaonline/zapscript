# Gabarito unificado de requisitos — atendimento omnichannel para o setor público

Status: **levantamento**. Data: 2026-12-08. Branch: `claude/determined-heisenberg-be16ih`.
Contexto: [`PLANO_PIVOT_B2B.md`](../PLANO_PIVOT_B2B.md) · [`docs/adr/0001-team-vira-organizacao.md`](adr/0001-team-vira-organizacao.md)

## Fontes cruzadas

| Sigla | Edital | Observação |
|---|---|---|
| **A** | CRMV-RJ (Conselho Regional de Medicina Veterinária do RJ) | 1 número WhatsApp, Instagram Direct, Messenger e Webchat; exige que a contratada **atue como BSP** e **veda subcontratar** |
| **B** | Prefeitura (município de Cacoal/RO, pelo horário de suporte citado no TR) | Suíte de 4 módulos (IA cognitiva, governança digital/PAD, portfólio/inteligência territorial, omnichannel); WhatsApp + widget; permite BSP com vínculo formal |

Os textos vieram colados pelo usuário a partir da análise de cada edital; **não li os PDFs originais**. Itens
"não definidos" ou divergentes no próprio edital estão na §17.

## Como ler

- **Fonte:** A, B ou A+B (a mesma exigência aparece nos dois e foi unificada).
- **Nível:** `O` obrigatório · `D` desejável. Quando as fontes divergem, o gabarito adota **o mais exigente**.
- **Hoje** (situação no repositório em 2026-12-08, verificada por leitura de código, não por execução):
  - **Tem** — implementado.
  - **Parcial** — existe base reaproveitável, mas incompleta.
  - **Falta** — não encontrado no repo.
  - **Serviço** — não é código: processo, contrato, equipe ou documento.
  - **Externo** — depende de terceiro (Meta, BSP, órgão, fornecedor de sistemas do município).
- Onde não consegui confirmar, a nota diz **"verificar"**.

---

## 1. Canais e mensageria (CAN)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| CAN-01 | Integração com a **API oficial do WhatsApp (Cloud API)** | A+B | O | Parcial | Envio, webhook, templates existem; Tech Provider ainda não aprovado; Atende/inbox ainda assumem Evolution (verificar se o Atende responde pela Cloud API) |
| CAN-02 | **Vedado** WhatsApp Web, QR Code, sessão espelhada, emulação, automação de navegador, APIs reversas, aparelho físico/chip pessoal | B | O | Falta | O produto ainda tem Evolution/Baileys. Para tenants de governo, **bloquear canal `evolution`** |
| CAN-03 | Contratada como **BSP/parceira oficial**; se houver BSP, **vínculo formal, responsabilidade por incidentes, confidencialidade, transição assistida e aviso de 30 dias** para troca | A (O: ser BSP) / B (O: formalizar se usar) | O | Externo | Não somos Solution Partner. B aceita BSP formal; A é mais restritivo (§17) |
| CAN-04 | **Número e WABA em nome do órgão**, no Business Manager dele; titularidade inalienável | A+B | O | Parcial | Embedded Signup cria no portfólio do cliente (confirmar); falta organização como titular (ADR 0001) |
| CAN-05 | **Portabilidade** da WABA e número em até 5 dias úteis, sem custo | A (B: colaborar) | O | Falta | Procedimento/runbook e ferramenta de desvinculação |
| CAN-06 | **Coexistência** do número na plataforma e no app WhatsApp Business, com histórico unificado, quando a Meta suportar | A | O | Falta | Confirmar disponibilidade da Meta no Brasil |
| CAN-07 | **Instagram Direct** e **Facebook Messenger** nativos, histórico unificado por contato | A | O | Falta | App Review adicional na Meta |
| CAN-08 | **Widget web incorporável** ao portal, sem redirecionar para ambiente externo, com IA, humano ou ambos; personalização visual; acessibilidade | A+B | O | Falta | `SupportWidget.tsx` é suporte interno do site, não é widget multi-tenant |
| CAN-09 | Arquitetura que **incorpore novos canais** sem nova licitação (e-mail, formulário, SMS, telefone só se autorizados) | A (O) / B (D) | O | Falta | Abstração `Channel` (`PLATAFORMA_BASE.md`) |
| CAN-10 | Contratada administra o número: webhooks, templates, eventos de entrega/falha, **qualidade da conta** | B | O | Parcial | Há templates, `metaQualityRating`, `metaMessagingLimitTier` |
| CAN-11 | Registrar recebimento, envio, **entrega, leitura**, falha e resposta; distinguir falha de webhook, autenticação e indisponibilidade do canal | B | O | Parcial | `InboundMessage`/`OutboundMessage` com status; sem leitura nem classificação das falhas |
| CAN-12 | Relatório mensal **auditável** por canal, número, categoria, item, id, data, status, quantidade, **conciliável com a Meta** | A+B | O | Falta | |
| CAN-13 | Contabilizar mensagens por **categoria Meta** (serviço, utilidade, marketing) e acompanhar consumo contra o contratado | A+B | O | Falta | |
| CAN-14 | **Cobrança só de mensagem entregue**, sem pacote fechado; falha não é faturada | B | O | Externo | Exige linha de crédito (Solution Partner) ou BSP; Tech Provider = cliente paga a Meta |

## 2. Atendimento humano e caixa de entrada (INB)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| INB-01 | **Caixa unificada**, todos os canais em tela única | A+B | O | Falta | |
| INB-02 | **Várias caixas segregadas** por secretaria, unidade, serviço, assunto, equipe ou canal | B | O | Falta | |
| INB-03 | **Perfis** com segregação de funções e permissões por equipe/usuário: administrador, gestor, supervisor, atendente, operador setorial, operador de protocolo, operador de PAD, curador, analista de dados, auditor somente leitura, fiscal do contrato | A+B | O | Parcial | `agent < manager < admin < owner` fixos (`teamScope.ts`); sem permissão configurável |
| INB-04 | **Filas e equipes ilimitadas**; distribuição manual/automática: sequencial/round-robin, menor carga, responsável fixo ou do contato, especialidade, prioridade, geografia; **limite de simultâneos** e **reatribuição automática** | A+B | O | Falta | Round-robin hoje só existe em Campanhas (entre números) |
| INB-05 | **Múltiplas sessões simultâneas** por agente, configurável | A | O | Falta | |
| INB-06 | **Transferência IA→humano** com histórico e dados, acionada por pedido, regra de confiança, risco, sigilo ou complexidade | A+B | O | Parcial | `humanTakeover`, status `escalated`, histórico preservado |
| INB-07 | **Resumo estruturado** ao humano: intenção, dados, documentos, evidências, motivo | B | O | Falta | |
| INB-08 | **Transbordo condicional**: sem agente ou fora do horário → mensagem personalizada e registro da demanda | A | O | Falta | |
| INB-09 | **Horários** por canal, calendários, feriados, plantões, mensagens fora do expediente | B | O | Falta | |
| INB-10 | **Notas internas**, menções e anexos internos (invisíveis ao cidadão); **chat interno** entre agentes e gestores | A+B | O | Falta | `TaskComment` é de tarefas |
| INB-11 | **Etiquetas, categorias, campos personalizados** e **motivos padronizados** de encerramento, transferência e pendência; classificar atendimentos em andamento e finalizados | A+B | O | Parcial | Tags no CRM; status simples (`open/escalated/closed`) |
| INB-12 | **Respostas rápidas** governadas com variáveis autorizadas; **macros** | A+B | O | Falta | Só templates Meta (`templates.ts`) |
| INB-13 | **Correção ortográfica pt-BR** e **status do atendimento em tempo real** | A | O | Falta | Spellcheck provavelmente trivial no campo de texto |
| INB-14 | **Mídia**: áudio, vídeo, imagem, localização, contatos, documentos, botões de resposta/ação, links | A | O | Parcial | Entrada de texto, imagem, áudio, vídeo, documento, figurinha |
| INB-15 | **Anexos seguros**: validação de tipo e tamanho, bloqueio de execução de arquivos inseguros, metadados, registro de upload/download/exclusão lógica | B | O | Falta | |
| INB-16 | **Pausas** dos atendentes com motivo, início e fim | A | O | Falta | |
| INB-17 | **Supervisão em tempo real**: conversas, filas, operadores, carga, gargalos; intervir, responder, associar | A+B | O | Falta | |
| INB-18 | **IA assistiva** ao servidor: sugerir resposta, resumo, classificação e próximos passos; consultar documentação oficial; **envio só sob controle do atendente** | A+B | O | Parcial | Módulo Copiloto (hoje liberado só por admin) |
| INB-19 | **Abrir protocolo a partir da conversa** com vínculo bidirecional e dados herdados; **enviar o nº do protocolo** ao cidadão; evitar duplicidade com protocolo ativo | B | O | Falta | Depende do módulo de protocolo (§6) |
| INB-20 | **Histórico unificado por contato** (CPF, CNPJ ou telefone), independente do canal, online na vigência; **importar base de contatos**; **variáveis personalizadas** reutilizáveis | A+B | O | Parcial | Hoje só por telefone; listas CSV em Campanhas |

## 3. Construtor de fluxos (FLX)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| FLX-01 | **Editor visual** de fluxos no-code, sem limite de quantidade | A | O | Falta | O Atende atual é IA + base de perguntas e respostas, sem fluxo |
| FLX-02 | **Teste simulado** e **versionamento** de fluxos | A | O | Falta | |
| FLX-03 | **Lógica condicional**: horários, feriados, perfil do contato | A | O | Falta | |
| FLX-04 | **Menus de botões e listas** de seleção | A | O | Falta | Mensagens interativas da Cloud API |
| FLX-05 | **Variáveis** e coleta de dados | A | O | Falta | |
| FLX-06 | **Integrações via API** e encaminhamento por regras de negócio | A | O | Falta | |
| FLX-07 | Criação e manutenção de **fluxos adicionais ilimitada**, sem custo | A | O | Serviço | Cláusula comercial |

## 4. Inteligência artificial (IA)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| IA-01 | Motor generativo + PLN em **português**: abreviações, regionalismos, erros, mensagens incompletas, sem depender só de menus; líder de mercado (GPT, Gemini, Claude, Azure AI ou equivalente) | A+B | O | Tem | Claude, OpenAI, Gemini, Groq em `services/ai-fallback.ts` |
| IA-02 | Identificar **intenção, assunto, entidade, criticidade, prioridade, unidade competente, necessidade de complementação, risco e sigilo** | B | O | Falta | |
| IA-03 | Manter **contexto da conversa**, sem repetir perguntas | B | O | Parcial | |
| IA-04 | Processar **áudio→texto, imagens, PDFs e documentos** | B | D | Parcial | Transcrição de áudio é o core do produto; imagem/PDF a verificar |
| IA-05 | **Seis agentes**: triagem de intenção + Registro, Processos Éticos, Fiscalização, Financeiro/Anuidades e Generalista/FAQ (A); isolamento por setor (B) | A (+B isolamento) | O | Falta | Um agente por número hoje |
| IA-06 | **Transferir a humano** em baixa confiança, conflito, falta de evidência oficial, assunto sensível ou pedido expresso | A+B | O | Parcial | `confidenceLevel`, escalada |
| IA-07 | **Guardrails** configuráveis que impeçam resposta fora do escopo institucional | A+B | O | Parcial | Nível de confiança e contexto do negócio; sem bloqueio verificável |
| IA-08 | IA **não pratica ato administrativo definitivo**, não encerra demanda nem emite documento oficial sem regra autorizada e supervisão humana | B | O | Falta | |
| IA-09 | **Governança obrigatória**: LLM externo genérico, FAQ vetorizado sem governança ou prompt fixo sem curadoria **não bastam** | B | O | Falta | Resolve-se com o §5 |
| IA-10 | **Sem limite de tokens**; vedado limitar conversas, **reduzir a qualidade, trocar por modelo inferior ou aumentar o tempo por volume**; dimensionar para 1× / 1,5× / 2× sem limite contratual | B | O | Falta | A cadeia de fallback hoje cai para modelos menores (Groq/Gemini): **conflita**. Degradar deve ser transferir a humano |
| IA-11 | **Troca de modelo** com aviso, testes de regressão e qualidade mantida; **registro de versões** de modelo, prompt, base, regras e conectores | B | O | Falta | |
| IA-12 | **Primeira resposta automática ≤ 10 s** em ≥ 95% das mensagens do mês | B | O | Falta | Precisa instrumentar |
| IA-13 | **Amostra mensal ≥ 30 conversas**: ≥ 90% corretas e respaldadas na base oficial ou transferidas | B | O | Falta | Ferramenta de amostragem e revisão |
| IA-14 | **Vedado usar dados para treinamento** de modelos de terceiros; **política de zero retenção / opt-out** | A+B | O | Falta | A cadeia de provedores envia a OpenAI, Groq, Gemini e Anthropic; restringir por contrato e trava no código. Confirmar os termos de cada provedor |
| IA-15 | **Informar** o tratamento de dados por terceiros (incl. IA) e transferência internacional **antes do início** | A+B | O | Serviço | Lista de suboperadores |
| IA-16 | **Aprendizado governado**: nunca alterar documentos oficiais, fluxos, respostas, prazos, valores ou contatos sem aprovação expressa; não criar norma, prazo, valor ou contato sem fonte oficial | B | O | Falta | |
| IA-17 | **Autoavaliação contínua**: groundedness, completude, segurança, fallback, transferência; taxa fundamentada, transferência, fallback, confiança média | B | O | Falta | |
| IA-18 | **Contingência** para indisponibilidade da IA | B | O | Parcial | Fallback entre provedores existe; a regra de degradação deve ser humano (IA-10) |
| IA-19 | **Reportar interações de IA** consumidas contra a cota | A | O | Parcial | `AiUsageLog` (tokens por função) |

## 5. Base documental governada (BASE)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| BASE-01 | **RAG** sobre documentos, resoluções, FAQs oficiais, com **soberania documental** (nenhum aprendizado substitui o documento aprovado) | A+B | O | Parcial | `AtendeKnowledgeBase` é lista de pergunta/resposta; sem documentos nem busca semântica |
| BASE-02 | **Ciclo de vida**: ingestão, atualização, versionamento, desativação, reprocessamento, curadoria, auditoria, com origem, data, versão e responsáveis | B | O | Falta | |
| BASE-03 | **Classificar o caminho da resposta**: fundamentada em documento oficial / com contexto aprendido / apenas observada / sem evidência suficiente | B | O | Falta | |
| BASE-04 | **Detectar contradições** entre documentos, respostas, prazos, valores, contatos, procedimentos; **curadoria semântica** com histórico de decisão, justificativa, data e responsável | B | O | Falta | |
| BASE-05 | **Detectar lacunas** semânticas e documentais e **drift semântico** | B | O | Falta | |
| BASE-06 | **Isolar** a IA por ambiente, base documental, unidade ou setor | B | O | Falta | |
| BASE-07 | Registrar a **versão da base que sustentou cada resposta** e permitir **auditoria retrospectiva** | B | O | Falta | |
| BASE-08 | Perfil de **curador** e fluxo de aprovação de conteúdo | B | O | Falta | Parte do INB-03 |

## 6. Governança digital: protocolo e processo administrativo (GOV)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| GOV-01 | **Protocolo único, permanente e rastreável** por demanda (data, hora, origem, assunto, canal, unidade, prioridade, status, prazo, responsável); registro, triagem, tramitação, complementação, despacho, resposta, encerramento, reabertura | B (A: nº de protocolo no atendimento) | O | Falta | |
| GOV-02 | **Ciclo de vida** com estados (abertura, triagem, qualificação, encaminhamento, tratamento, pendência, resposta, resolvido, encerrado, cancelado, reaberto) e **trilha automática** em cada transição | B | O | Falta | |
| GOV-03 | **Subtarefas** vinculadas ao protocolo com responsável, prazo, anexos e histórico | B | O | Parcial | Módulo Tarefas existe; sem vínculo com protocolo |
| GOV-04 | **Busca** combinada por número, cidadão, CPF/CNPJ, telefone, e-mail, período, assunto, unidade, status, canal, sigilo | B | O | Falta | |
| GOV-05 | **Histórico protegido** contra alteração por usuários comuns | B | O | Falta | |
| GOV-06 | **Processo Administrativo Digital (PAD)**: tipos, etapas, documentos obrigatórios, checklist, prazos, assinaturas, documento final | B | O | Falta | |
| GOV-07 | **Documento final e certidão** com código verificador e validação posterior | B | O | Falta | |
| GOV-08 | **Portal público de acompanhamento** e **área do cidadão** (manifestações, e-SIC, anexos), sem expor dados pessoais | B | D | Falta | |
| GOV-09 | **Painel do operador**: fila, detalhe, SLA, ações (responder, despachar, transferir, reatribuir, pausar, encerrar, reabrir, bloquear automação) com auditoria | B | O | Falta | |
| GOV-10 | **SLA**: tempos de 1ª resposta, atendimento, resolução, fila, etapa, prazo restante, risco de atraso; **alertas** com antecedência; **escalonamento hierárquico automático**; SLA configurável por canal, caixa, equipe, assunto, prioridade | B | O | Falta | |
| GOV-11 | **Análise de risco** (baixo, médio, alto, crítico) | B | O | Falta | |
| GOV-12 | **Satisfação do cidadão**: **CSAT e NPS** ao fim do atendimento, por período, canal, equipe e agente | A (O) / B (D) | O | Falta | `NpsResponse` é do produto, não do atendimento |
| GOV-13 | **Hash/integridade** de documentos e exportações; **assinatura digital** de documentos oficiais | B | D | Falta | |
| GOV-14 | **Extração completa** do histórico de um cidadão, protocolo ou processo | B | O | Parcial | Exportação de dados do usuário em `privacy.ts`, não por cidadão/protocolo |
| GOV-15 | **Contingência** para indisponibilidade de módulos, integrações e IA | B | O | Falta | |
| GOV-16 | Funções **tributárias da Fazenda** somente quando ativadas | B | D | Externo | Escopo de outro sistema |

## 7. Portfólio de gestão e inteligência territorial (PRT) — apenas edital B

Escopo de **gestão pública**, fora do produto atual. Todos `O`, todos **Falta** (exceto onde indicado).

| ID | Requisito unificado | Nota |
|---|---|---|
| PRT-01 | Cadastro de projetos, programas, obras, serviços, ações, eventos, entregas, convênios, parcerias e iniciativas legislativas; identificação única (título, descrição, objetivo, categoria, secretaria, gestor, equipe, prioridade, situação, datas) | |
| PRT-02 | Hierarquia programa → projeto → ação → etapa → entrega → atividade; iniciativas intersetoriais; dependências e predecessoras | |
| PRT-03 | Status do ciclo de vida (planejamento a cancelado) com registro das mudanças | |
| PRT-04 | Metas quantitativas e qualitativas com **% de execução automático** | |
| PRT-05 | Cronogramas com etapas, marcos, previsto × realizado, atraso; **detecção de prazo vencido ou sem atualização** | `Task` cobre tarefa simples, não cronograma |
| PRT-06 | **Linha do tempo** por iniciativa e **reconstrução do estado em data passada** | |
| PRT-07 | **Valores** previstos, estimados, contratados, executados e saldo; múltiplas fontes de recurso; distinção nos painéis | |
| PRT-08 | **Atos normativos** (leis, decretos, portarias) vinculados às iniciativas | |
| PRT-09 | **Cadastro administrativo de cidadãos** com detecção de duplicidade **sem fusão automática irreversível**; **vedado** registrar preferência política, intenção de voto ou classificação político-eleitoral | O cadastro de contatos atual é por telefone |
| PRT-10 | **Mapa interativo** e **georreferenciamento** de obras, equipamentos e eventos; indicadores territorializados agregados | |
| PRT-11 | **Repositório** de documentos e evidências com versões | |
| PRT-12 | **Dashboard executivo** (ativas, concluídas, atrasadas, metas, entregas, valores) e exportação de indicadores | |
| PRT-13 | **Consulta em linguagem natural** sobre o portfólio, citando as fontes; IA nunca altera dado oficial sem validação | |
| PRT-14 | **Alertas** configuráveis (prazo, meta, documento, cadastro incompleto) com escalonamento | |
| PRT-15 | **Relatórios** gerenciais exportáveis (PDF, planilha, estruturado), incluindo **dossiê** da iniciativa | |

## 8. Campanhas e mensagens ativas (CAM)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| CAM-01 | Disparo por **templates aprovados pela Meta** (utilidade, marketing, serviço), individual e em lote | A+B | O | Tem | Módulo Campanhas |
| CAM-02 | **Segmentação** (serviço, território, secretaria, critério autorizado), **agendamento**, **limite de volume**, acompanhamento em tempo real | A+B | O | Parcial | Segmentação e agendamento existem; critério territorial/secretaria é do tenant de governo |
| CAM-03 | **Opt-in e opt-out**; marketing só com consentimento | A+B | O | Parcial | `CampanhaOptOut`; opt-in só no CRM |
| CAM-04 | **Respostas** entram na caixa unificada, atendidas por IA ou servidor, com possibilidade de protocolo | B | O | Falta | Depende do INB-01 e GOV-01 |
| CAM-05 | **Aprovação prévia** de cada campanha pela unidade de comunicação, registrada | B | O | Falta | Fluxo de aprovação |
| CAM-06 | Vedar **promoção pessoal** de autoridades e servidores (art. 37, § 1º, CF) | B | O | Falta | Regra e checklist de conteúdo |
| CAM-07 | **Pagamento só por mensagem entregue**, sem mínimo; **reenvio sem custo** de falhas imputáveis | B | O | Externo | Ver CAN-14 |
| CAM-08 | **Relatório por campanha** (enviadas, entregues, lidas, falhas, opt-out), por template e categoria Meta, em até 2 dias úteis | A+B | O | Parcial | Relatórios de Campanhas existem |

## 9. Relatórios, painéis e auditoria (REL)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| REL-01 | **Dashboard em tempo real**: filas, agentes online, tempo de resposta, volume por canal | A+B | O | Parcial | `/atende/dashboard`, `/metrics`, `/report` |
| REL-02 | **TMA, TME, abandono**, produtividade por agente/equipe, volumes por canal | A+B | O | Falta | Faltam os timestamps (fila, 1ª resposta, atribuição) |
| REL-03 | **Exportação** em CSV, XLSX, PDF ou JSON de interações e relatórios | A+B | O | Parcial | CSV de conversas; PDF/DOCX/CSV/XLS no core |
| REL-04 | **Auditoria completa**: executor, data/hora, ação, objeto, **valores anteriores e novos**, origem, canal, **IP**, resultado; acessos, alterações de configuração, consultas e edições de dados sigilosos | A+B | O | Falta | `AuditLog` atual é de admin da plataforma |
| REL-05 | **Consumo × contratado**: usuários, armazenamento, mensagens por categoria, interações de IA | A+B | O | Falta | |
| REL-06 | **Relatório mensal de execução** (uso dos módulos, atendimentos, protocolos, mensagens, armazenamento, disponibilidade, chamados, integrações) — condição de pagamento | A+B | O | Falta | Gerador automatizado |

## 10. API e integrações (API)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| API-01 | **REST/JSON e webhooks** com autenticação, escopo, logs, revogação de credenciais | A+B | O | Tem | `/public/v1`, chaves com escopo, webhook assinado |
| API-02 | **Documentação técnica** atualizada: endpoints, autenticação, parâmetros, formatos, exemplos | A+B | O | Parcial | `docs/API_PUBLICA_V1.md`; sem OpenAPI. Hoje 1 webhook por usuário |
| API-03 | Integração com sistemas do cliente **apenas por meios formais**; vedada automação por tela | A+B | O | Tem | Só API |
| API-04 | **Integrações municipais**: IPTU 2ª via, certidão negativa, CIPTEA, fibromialgia, idoso, CadÚnico/assistência, SEMTTRAN, AMEC, reserva de horários, inscrição em jogos; **+5 novas** na vigência | B | O | Externo | Depende de API de cada sistema; ausência de API não autoriza scraping |
| API-05 | Integração com CRM/ERP do órgão fora do escopo inicial, mas **viável depois** | A | O | Tem | |
| API-06 | **Vedado** acesso direto a banco, engenharia reversa, raspagem de tela, compartilhamento de credenciais | B | O | Parcial | |

## 11. Segurança, LGPD e dados (SEC)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| SEC-01 | **LGPD**: órgão controlador, contratada operadora; medidas técnicas e administrativas; **encarregado indicado em até 10 dias** da assinatura | A+B | O | Serviço | DPA, RIPD de apoio, nomeação |
| SEC-02 | **Suboperadores** só com autorização prévia por escrito (exceto nuvem e API de mensageria informados até a assinatura) | B | O | Serviço | Lista de suboperadores |
| SEC-03 | **Criptografia em trânsito (TLS) e em repouso** | A+B | O | Parcial | TLS no nginx/certbot (incidente de certificado em 20/11); mensagens em texto no Postgres (disco criptografado pelo provedor: verificar) |
| SEC-04 | **Autenticação individual**, controle de acesso por perfis, **segregação lógica** (ambiente do órgão e unidades, sem mistura de documentos, atendimentos, dados, históricos e configurações) | A+B | O | Parcial | Isolamento por `userId`; faltam organização e RLS (ADR 0001) |
| SEC-05 | **Sigilo** de dados institucionais, cadastrais e processos éticos | A+B | O | Serviço | |
| SEC-06 | **Dados sensíveis** (saúde, deficiência, assistência social): acesso restrito, minimização, **registro de todas as consultas** | B | O | Falta | Ligado ao REL-04 |
| SEC-07 | **Território nacional** preferencial; **transferência internacional informada** | A (omisso) / B | O | Parcial | Vultr em São Paulo; verificar região do Supabase; provedores de IA processam no exterior |
| SEC-08 | **Propriedade do órgão** sobre dados e históricos; **histórico integral online** por toda a vigência | A | O | Parcial | Arquivamento de conversas > 90 dias e `onDelete: Cascade` em conflito |
| SEC-09 | **Mídias preservadas** (originais) e disponíveis | A | O | Falta | Não guardamos a mídia do WhatsApp; links da Meta expiram |
| SEC-10 | **Entrega ao término** em formato interoperável: JSON/NDJSON, CSV, XLSX, mídias em extensão/resolução originais, PDFs de transcrição, **dicionário de dados** (XML ou JSON Schema); **eliminação em 30 dias com declaração**; vedado reter, deletar ou dificultar acesso | A+B | O | Parcial | Exportação JSON de usuário existe; resto falta |
| SEC-11 | **Retenção e exclusão** como política documentada; proteção de dados contra perda e alteração; **backup diário** | B | O | Parcial | Verificar backups do Supabase e do servidor |
| SEC-12 | **Incidente de segurança comunicado em até 24 h** | A (24 h, obrigações) / B (TR 24 h; edital 48 h) | O | Serviço | Adotar 24 h (§17) |
| SEC-13 | **Hospedagem empresarial** com **ISO/IEC 27001** ou equivalente; datacenters certificados | A+B | O | Externo | Levantar certificados de Vultr e Supabase |

## 12. Não funcionais (NFR)

| ID | Requisito unificado | Fonte | Nível | Hoje | Nota |
|---|---|---|---|---|---|
| NFR-01 | **Disponibilidade mensal ≥ 99,9%** (A) / ≥ 99,5% (B); metodologia de apuração a definir | A+B | O | Falta | Adotar 99,9%. Um servidor, deploy manual; houve 16 h de certificado expirado |
| NFR-02 | **RTO ≤ 4 h** (incidente crítico) e **RPO ≤ 24 h** | B | O | Falta | Definir e testar restauração |
| NFR-03 | **Picos** de mensagens simultâneas (comunicados, eventos, emergências); 1,5× e 2× | B | O | Parcial | Webhook + fila ajudam; falta teste de carga |
| NFR-04 | **TME < 40 s** e **CSAT > 85%** nas interações receptivas | A | O | Falta | Medição (REL-02, GOV-12) |
| NFR-05 | Interface **web responsiva**, sem instalação, navegadores modernos; **acessibilidade** (WCAG/eMAG); **linguagem simples** | A+B | O | Parcial | |
| NFR-06 | **Modular**: ativar, parametrizar, restringir ou ampliar componentes por módulo | B | O | Tem | `Entitlement`, `moduleGate` |
| NFR-07 | **Capacidade**: B — até 50 usuários, 30 GB, 40 mil mensagens/mês; A — 600 mil mensagens, 20 mil ativas, 360 mil interações de IA, 24.398 registros | A+B | O | Parcial | Medir e reportar (REL-05) |

## 13. Implantação, treinamento e operação assistida (IMP) — serviço

| ID | Requisito unificado | Fonte | Nível |
|---|---|---|---|
| IMP-01 | Implantação em **até 60 dias corridos** da ordem de serviço (módulos/canais sem terceiros); integrações municipais: 60 dias após disponibilização de credenciais/APIs; órgão fornece acessos e documentos em 10 dias | A+B | O |
| IMP-02 | **Levantamento e mapeamento dos processos** de atendimento | A | O |
| IMP-03 | **Cronograma/plano de implantação** (etapas, prazos, responsáveis, dependências, riscos, contingência) aprovado antes da execução e **antes de cada ativação por secretaria** | A+B | O |
| IMP-04 | Ativação do número na API oficial; **testes funcionais e de integração**; correção de falhas | A+B | O |
| IMP-05 | **Parametrização ordinária** de fluxos, perfis, regras, painéis e integrações; ingestão da base documental; filas, etiquetas, categorias | A+B | O |
| IMP-06 | **Go-Live com apoio** e **operação assistida ≥ 15 dias** | A+B | O |
| IMP-07 | **Treinamento** de administradores, gestores, supervisores, atendentes, **curadores** e auditores; transferência formal de conhecimento; **manuais em português** | A+B | O |
| IMP-08 | Relatório de implantação e **relatório assinado por secretaria** (itens ativados, limites, testes, pendências, reavaliação) | B | O |
| IMP-09 | Sem migração de dados legados; **importação controlada** de bases cadastrais | A+B | O |

## 14. Suporte e nível de serviço (SUP) — serviço

| ID | Requisito unificado | Fonte | Nível |
|---|---|---|---|
| SUP-01 | Suporte por **sistema de chamados, e-mail, telefone e WhatsApp** por 12 meses, sem limite de chamados; horário comercial **7h30–17h30** + canal **24x7** para crítico | A+B | O |
| SUP-02 | **Severidade crítica/urgente**: início em até **30 min** (B) / 2 h (A), 24x7, solução ou contorno em **4 h**. Alta: 1 h / 8 h. Média: 4 h úteis / 2 dias úteis. Baixa: próximo dia útil / 5 dias úteis. **Adotar o mais exigente (B)** | A+B | O |
| SUP-03 | **Manutenção** corretiva, preventiva e evolutiva sem custo; manutenções programadas comunicadas com **24 h** de antecedência | B | O |
| SUP-04 | **Comunicar andamento** de incidentes, providências, dependências de terceiros e previsão de restabelecimento; avisar o fiscal em **24 h** de ocorrência anormal | A+B | O |
| SUP-05 | **Curadoria operacional** de **≥ 4 h/mês** (indicadores, fluxos, IA, orientação), registrada com o fiscal | A+B | O |
| SUP-06 | **Glosas** (B): até **10%** da mensalidade do Item 1 — disponibilidade (2%, 5%, 10%), chamados fora do prazo (1%, 0,5%, 0,2%, 0,1%), parâmetros de IA descumpridos (1% cada); 3 meses seguidos ou 5 alternados = inexecução parcial; contraditório de 5 dias úteis | B | O |
| SUP-07 | **Preposto** aceito pela Administração; **sem subcontratar** (A) | A+B | O |
| SUP-08 | **Regularidade fiscal** (SICAF ou documentos) até o dia 30 do mês seguinte; arcar com dimensionamento incorreto dos quantitativos | A+B | O |

## 15. Entregáveis e critérios de aceite (ACE) — serviço

| ID | Entregável | Fonte |
|---|---|---|
| ACE-01 | Cronograma/plano de implantação aprovado | A+B |
| ACE-02 | Manuais de uso, guias de configuração e documentação de operação/suporte (português, digital) | A+B |
| ACE-03 | **Documentação técnica** (arquitetura, canais, segurança, integração, governança cognitiva, dados, suporte, continuidade, auditoria, logs, fluxos, base documental) com a proposta | B |
| ACE-04 | Documentação das APIs e dos mecanismos de integração | A+B |
| ACE-05 | **Dicionário de dados** e especificação de schema | A+B |
| ACE-06 | Registro da configuração inicial (usuários, perfis, filas, canais, templates, fluxos, documentos, integrações) | B |
| ACE-07 | **Registro de versões** de modelo, prompt, base, regras e conectores com **testes de regressão** homologados | B |
| ACE-08 | **Relatório mensal** de execução: condição de pagamento, com aceite, ressalvas e glosas | A+B |
| ACE-09 | Termos de **recebimento provisório (por etapa, em ata) e definitivo**, com módulos verificados, critérios, evidências e pendências | A+B |
| ACE-10 | Registro das atividades de curadoria e recomendações | A+B |
| ACE-11 | **Exportação integral** ao término, sem ônus | A+B |

## 16. Habilitação, prova de conceito e amostra (HAB)

| ID | Requisito | Fonte | Hoje |
|---|---|---|---|
| HAB-01 | **SICAF**, certidões e regularidade fiscal | A+B | Serviço |
| HAB-02 | **Atestado de capacidade técnica**: atendimento por **API oficial do WhatsApp integrado a protocolo, ≥ 4.000 mensagens/mês**, e **IA com base documental e transferência humana usada por ≥ 5 usuários internos**; atestados somáveis. **Não aceita** WhatsApp Web, chatbot de menu, FAQ estático ou CRM sem governança pública | B | Falta |
| HAB-03 | **Prova de conceito** (B): Parte A com **14 requisitos eliminatórios** + Parte B com **60 características pontuáveis** (exige 57 pontos, 95%); demonstração de até 2 dias úteis, convocação com 5 dias úteis de antecedência, dados fictícios; cenários de mensageria oficial, atendimento humano, IA, base documental, protocolos, integração IPTU/certidão, painéis, perfis, LGPD e campanhas | B | Falta |
| HAB-04 | **Matriz de aceite funcional** (itens 24 a 24.30 do TR de B) e roteiro de homologação integrada | B | Falta |
| HAB-05 | **Amostragem mensal** de conversas pela fiscalização (ver IA-13) | B | Falta |
| HAB-06 | Edital de B cita carta de solidariedade do fabricante e amostra "se o TR exigir"; o TR não exige | B | n/a |

---

## 17. Conflitos entre as fontes e como foram unificados

| Tema | A (CRMV-RJ) | B (Prefeitura) | Adotado |
|---|---|---|---|
| BSP | **Obrigatório** ser BSP/parceira oficial; **veda subcontratar** | Aceita BSP com vínculo formal; suboperador de mensageria permitido se informado até a assinatura | B é **compatível** com o caminho Tech Provider; A exige esclarecimento |
| Disponibilidade | 99,9% | 99,5% (+RTO 4 h, RPO 24 h) | **99,9%** |
| Suporte crítico | início 2 h, solução 4 h | início **30 min**, solução 4 h | **30 min / 4 h** |
| Incidente de segurança | 24 h | TR 24 h × edital 48 h | **24 h** |
| Treinamento de IA | Zero retenção / sem treino público | Sem treino de terceiros; troca de modelo com regressão | **Zero retenção contratual + regressão** |
| Canais | WhatsApp, Instagram, Messenger, Webchat | WhatsApp + widget | União: os quatro |
| Titularidade WABA | CRMV-RJ | Município | **Órgão contratante** |
| CSAT/NPS | Obrigatório | Desejável | **Obrigatório** |
| Suporte horário | comercial vs 24x7 divergem no próprio A | 7h30–17h30 + 24x7 crítico | 7h30–17h30 + 24x7 crítico |
| Preposto | no local do serviço (contraditório num SaaS) | — | Pedir esclarecimento |

### Lacunas dos próprios editais (pedir esclarecimento)

- A: critérios objetivos de aceite e prazo de homologação; metodologia de TME, CSAT e disponibilidade; período de contagem das 600 mil mensagens e 360 mil interações de IA; localização do datacenter; acessibilidade; penalidades sem percentual; preposto presencial.
- B: carga horária/local de treinamento; lista dos 14 requisitos eliminatórios e das 60 características (consta no TR, não colado aqui); critérios para o aceite definitivo.

---

## 18. Resumo por situação (cobertura atual)

Contagem das 124 linhas de requisito das tabelas §1 a §6 e §8 a §12 (§7 é escopo de outro produto; §13 a §16 são serviço/habilitação). Calculada por script no momento da gravação; é uma leitura do repo, não um teste.

| Situação | Qtde | % |
|---|---|---|
| Tem | 6 | 5% |
| Parcial | 35 | 28% |
| Falta | 71 | 57% |
| Serviço | 6 | 5% |
| Externo | 6 | 5% |

Por bloco (Tem / Parcial / Falta / outros): CAN 0/4/8/2 · INB 0/6/14/0 · FLX 0/0/6/1 · IA 1/6/11/1 · BASE 0/1/7/0 · GOV 0/2/13/1 · CAM 1/3/3/1 · REL 0/2/4/0 · API 3/2/0/1 · SEC 0/6/2/5 · NFR 1/3/3/0.

O que já está "Tem": motor de IA, API pública/webhooks, disparo por templates, integração por API formal, modularidade. Os blocos com maior distância são **fluxos, base documental governada, protocolo/GOV, inbox e supervisão**.

## 19. Decisão estratégica que sai do cruzamento

1. **B é o melhor alvo.** A API oficial é "disponibilizada ou autorizada pela Meta", BSP é permitido se formalizado, e provedores de mensageria são suboperadores aceitos. O edital A, ao contrário, exige ser BSP **e** proíbe subcontratar.
2. **B é uma suíte de gestão pública.** Só dois dos quatro módulos (IA cognitiva e omnichannel) conversam com o produto; **protocolo/PAD** é um módulo novo grande; **portfólio e inteligência territorial** (§7) é outro produto. Opções: parceria/consórcio com fornecedor de gestão pública (verificar se o edital admite consórcio), construir o MVP só de omnichannel + protocolo para outros órgãos, ou não concorrer.
3. **O atestado exigido em B é alcançável**: ≥ 4.000 mensagens/mês pela API oficial, integradas a protocolo, e IA com base documental usada por ≥ 5 usuários. Um cliente B2B privado pode gerar esse atestado — **confirmar com o edital se atestado de entidade privada é aceito**. Isso deve guiar o desenho do piloto da Fase 2 do plano de pivô.
4. **Duas proibições mudam o código já**: não oferecer Baileys a tenants de governo (CAN-02) e não degradar a IA para modelos inferiores sob carga (IA-10).
5. **Custo da IA "sem limite de tokens"** é risco comercial: o preço do Item 1 precisa absorver 1,5× a 2× do volume sem teto. Medir com `AiUsageLog` antes de propor preço.
6. **Mensagens de marketing para governo** (100 mil/12 meses em B): a política da Meta para contas governamentais restringe promoção. Confirmar com a Meta se comunicação institucional na categoria *marketing* é aceita.

## 20. Ordem de construção sugerida (épicos)

1. **E0 Fundação**: organização/tenant com RLS, titularidade do WABA, trava de canal para governo, auditoria por organização (ADR 0001).
2. **E1 Inbox omnichannel**: INB-01 a INB-20, filas/distribuição, supervisão, SLA básico.
3. **E2 Protocolo**: GOV-01 a GOV-05, GOV-09 a GOV-12, vínculo conversa↔protocolo.
4. **E3 IA governada**: BASE-01 a BASE-08, IA-02, IA-06 a IA-18, agentes especializados.
5. **E4 Fluxos**: FLX-01 a FLX-06.
6. **E5 Canais**: widget (CAN-08), depois Instagram e Messenger (CAN-07).
7. **E6 Métricas e conformidade**: REL-01 a REL-06, SEC-08 a SEC-11, relatório mensal.
8. **E7 Operação**: NFR-01/02 (HA, backup, RTO/RPO), runbook 24x7, status page.
9. **E8 Opcionais de B**: PAD completo (GOV-06/07), portal do cidadão, portfólio (§7), só com parceiro ou demanda.
