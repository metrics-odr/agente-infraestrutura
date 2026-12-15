# Manual de Infraestrutura: Dr Thiago Virgili (Kommo + n8n + Planilha Central)

Levantado em 20/11/2026. Fonte: leitura direta da API do Kommo (somente GET), do n8n e da planilha, mais prints das telas de automação enviados pelo Eduardo.

> **Como ler:** cada item está marcado como **Verificado** (lido da API, do n8n ou da planilha), **Visto em print** (tela do Kommo, sem leitura por API) ou **Não verificado** (existe, mas não consegui ler o conteúdo). Nunca gravar tokens ou senhas aqui: só o nome da credencial e onde ela fica.
>
> Guia operacional do cliente: [`clientes/drthiago.md`](clientes/drthiago.md). Para replicar em outra conta: [`manual-implementacao-kommo.md`](manual-implementacao-kommo.md).

> **Para o agente (Claude) que ler este manual numa sessão nova:** este documento descreve a conta Kommo da **Contour Clinique** (`contourculptclinique`, Dr Thiago Virgili e Dra Fernanda) e tudo o que está ligado a ela. Para qualquer pedido sobre o Kommo desse cliente, leia nesta ordem: §6 (riscos), §2 (Kommo), §3 (planilha), §4 (n8n), §5 (projeto Lead Ads) e §7 (o que ainda não se sabe). **O que está em §7 não foi verificado: não afirmar como fato, perguntar ao Eduardo ou ler a tela.** O que a API não entrega (Salesbots, automações, mensagens e vídeos dos follow-ups) só se conhece por print ou vídeo do Eduardo. Vocabulário: *lead de entrada* = etapa pré-funil (unsorted); *Salesbot / Robô de vendas* = bot do Kommo; *Beehive* = integração da landing page; *FUP* = follow-up; *entity_id* = id do lead no Kommo.

## 1. Visão geral

```
Meta Ads ─┬─ Anúncio click-to-WhatsApp ─► WhatsApp (Dr Thiago V) ─► Kommo ─► webhook ─► n8n ─► Planilha Central (Conversas Iniciadas)
          ├─ Lead Ads (formulário) ──────► Planilha Central (Lead Instant Form)   [integração com o Kommo: EM PROJETO, nada ligado]
          └─ Landing page (Beehive) ─────► Kommo (tag "LP - Dr Thiago")
Kommo: lead movido p/ AGENDADO ─► webhook ─► n8n ─► Planilha Central (Agendamentos)
```

| Sistema | Identificação | Status |
|---|---|---|
| Kommo | [contourculptclinique.kommo.com](https://contourculptclinique.kommo.com), account ID `36177499` | Verificado |
| n8n | [n8n.srv2164786.hstgr.cloud](https://n8n.srv2164786.hstgr.cloud), pasta [`DrThiago`](https://n8n.srv2164786.hstgr.cloud/projects/srRTMbP5mWVNIiQr/folders/YRtSf5VPUy0aOp7Q/workflows) (`YRtSf5VPUy0aOp7Q`) | Verificado |
| Planilha | [Dr Thiago \| Planilha Central](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit) (`1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk`), dona: `drthiagovirgili.coprod@gmail.com` | Verificado |
| Make (legado) | Cenário `Dr Thiago Conversas`, **pausado, não religar** | Ver `clientes/drthiago.md` §9 |

## 2. Kommo

### 2.1 Conta e acesso
- Subdomínio `contourculptclinique` (também `.amocrm.com`), account ID `36177499`.
- API v4 por **token de longa duração** de uma integração privada chamada "n8n" (validade informada: 2031). O token não fica no repositório. No n8n: credencial Bearer `Cred | DrThiago | Kommo API - contourculptclinique (Bearer)` (ID `PmUQ0wuZMqEO5hMV`).
- A API responde `application/hal+json`: nos nós HTTP do n8n, **Response Format = JSON**.
- Respostas **sem conteúdo (204)** acontecem quando a consulta não acha nada (ex.: `GET /leads/unsorted` sem leads pendentes). O nó HTTP do n8n dá erro nesse caso: tratar com `onError: continueRegularOutput`.
- **Controle de duplicatas do Kommo: desligado** (Visto em print). Toda deduplicação é feita pelo n8n.

### 2.2 Funis (Verificado)
A conta tem **9 funis**, de **dois profissionais** (Dr Thiago e Dra Fernanda). **Nunca mexer nos funis da Dra Fernanda ao trabalhar para o Dr Thiago.**

| ID | Funil | Pertence a | Leads de entrada (unsorted) |
|---|---|---|---|
| **`13296523`** | **Dr Thiago - PRÉ VENDAS E AGENDAMENTOS** (principal) | Dr Thiago | Ligado |
| `13599039` | Dr Thiago - Follow Up (Bot Triagem) | Dr Thiago | Desligado |
| `14577156` | Dr. Thiago - Comercial | Dr Thiago | Ligado |
| `13311463` | Dr. Thiago Pós Venda | Dr Thiago | Desligado |
| `14055675` | Dra Fernanda - PRÉ VENDAS E AGENDAMENTOS | Dra Fernanda | Ligado |
| `14522244` | Dra Fernanda - Follow Up (Bot Triagem) | Dra Fernanda | Ligado |
| `14577204` | Dra Fernanda - Comercial | Dra Fernanda | Ligado |
| `13311459` | Atendimento | Geral | Desligado |
| `14577392` | Dra Fernanda - Pós Venda | Dra Fernanda | Ligado |

### 2.3 Etapas do funil principal `13296523` (Verificado)
| ID | Etapa | Observação |
|---|---|---|
| `102536263` | **Leads de entrada** | Etapa pré-funil (unsorted) |
| `102536315` | **Atendimento IA** | Onde caem os leads de WhatsApp e da landing page |
| `112619560` | Em Conversa | |
| `112180672` | Respondeu Follow Up | |
| `112179820` | Qualificado | |
| `112619564` | Em negociação | |
| `105162499` | aguardando pgto consulta | |
| `108496639` | **AGENDADO** | Gatilho do fluxo de agendamentos |
| `113775588` | CONFIRMADO | |
| `108496759` / `108496763` / `108496767` | Follow-up 24h / 3 dias / 7 dias | |
| `102536331` / `113180496` / `105163827` | Follow-up 15 / 20 / 30 dias | |
| `112626540` / `112626544` / `113180500` | Follow-up 45 / 60 / 90 dias | |
| `108496771` | NEGOCIAÇAO FUTURA | |
| `142` | Compareceu e fechou procedimento | Etapa de ganho |
| `143` | Sem retorno / Encerrado | Etapa de perda |

Etapas dos demais funis do Dr Thiago (IDs completos): `Follow Up (Bot Triagem)` `104937611` entrada, `108496119`…`108496131`, `112180036`, `112180040`, `112180044`; `Comercial` `112619628` entrada, `112783296`…`112783328`; `Pós Venda` `102653711` entrada, `102653715` Base de Clientes e `Pós 1..6`. Levantamento completo pode ser refeito com o fluxo de leitura (§4.4).

### 2.4 Campos personalizados de lead (Verificado)
| ID | Campo | Tipo | Valores / observação |
|---|---|---|---|
| `2329388` | Origem | select | Trafego, Instagram, Indicação, Google, Recorrencia, Propaganda/Vendedor, Manychat (T)-(C) |
| `2329398` | Profissional | select | Dra. Fernanda, Dr. Thiago, Outros |
| `2608521` | Cidade | select | São Paulo - SP, Presidente Prudente - SP, Outra Cidade |
| `2608523` | Responsável Atendimento | select | Luila, Daniela, Heloisa |
| `2613405` | Queixa / Área de Interesse | textarea | |
| `2613435` | Procedimento de Interesse | multiselect | EndoMELA, Mini Abdominoplastia, Mini Lifting (Abdômen, Braço, Perna), Lifting outras áreas, Correção de Cicatrizes, Deep Plane Facelift… |
| `2613473` | Região do Procedimento | multiselect | Abdômen, Posterior, Braços, Tórax, Coxas, Interno de Coxas, Papada, Pubiana |
| `2614065` | Segmento Follow-up | select | Abdômen Fem, Abdômen Masc, Tórax, Braços, Glúteos, Facial. Os robôs de follow-up têm um bot por segmento com os mesmos nomes (provável dependência, não confirmada) |
| `2613441` / `2613443` | Procedimento Fechado / Próximas Oportunidades | multiselect | |
| `2329404`, `2603232`, `2613567` | Data Agendamento, Próxima consulta, Data de atendimento | date_time | |
| `2613403` | N.A Follow Up | checkbox | |
| `2622997`, `2622999` | ID Agendamento / Procedimentos agendados (Clínica Experts) | text | Integração com a Clínica Experts |
| `2312340`…`2312358` | utm_content, utm_medium, utm_campaign, utm_source, utm_term, utm_referrer, referrer, gclientid, gclid, fbclid | tracking_data | Rastreamento nativo |
| `2617935`…`2617945` | Meta Ads: ID do anúncio, conjunto, campanha, criativo, fonte, ref | tracking_data | Rastreamento de anúncio do Meta |

**Campos do contato:** `2312332` Telefone (código `PHONE`, multitext, enum `MOB`/`WORK`…), `2312334` E-mail, `2312330` Posição, `2613917` Assinatura de marketing (Opt-in/Opt-out), `2622995` ID Paciente (Clínica Experts).

### 2.5 Tags de lead (Verificado)
`Daniela` (319383), `Heloisa` (319979), `luila` (319625), `May` (324667), `Prudente` (320191), `FALHA` (320381), **`LP - Dr Thiago`** (275010), `LP - Dra Fernanda` (314763).

### 2.6 Como os leads reais estão hoje (amostra de 100 leads do funil, 20/11/2026)
- Leads de WhatsApp entram com nome **`Lead #<id>`**, na etapa **Atendimento IA**, com **uma tag de atendente (`Daniela` ou `Heloisa`) em rodízio**, e **sem campos personalizados preenchidos**.
- Leads da landing page entram com nome **`Lead Site - <nome>`**, na etapa Atendimento IA, com a tag **`LP - Dr Thiago`**.
- Responsável do lead: sempre o mesmo usuário (`14920695`) nessa amostra. A atribuição à equipe parece ser pela tag, não pelo responsável. **Inferência**, não confirmada com o robô aberto.
- Distribuição na amostra: 49 Em Conversa, 40 Atendimento IA, 5 Follow-up 3 dias, 2 Respondeu Follow Up, 2 Qualificado.

### 2.7 Automações do funil `13296523` (Visto em print, conteúdo dos bots Não verificado)
| Etapa | Gatilho | Ação | Condição |
|---|---|---|---|
| Leads de entrada | Quando criado nesta etapa | Salesbot **Distribuição** | Nenhuma (todo lead) |
| Leads de entrada | Quando criado nesta etapa | Salesbot **Entrada Thiago** | Nenhuma (todo lead) |
| Atendimento IA | Quando criado nesta etapa | Salesbot **LP - Dr Thiago (Beehive) 2** | Só leads com a tag `LP - Dr Thiago` |
| Atendimento IA | Quando criado nesta etapa | **Webhook** (alimenta a aba Conversas) | — |
| Atendimento IA | Quando movido para esta etapa | **Webhook** | — |
| Follow-up 24h / 3d / 7d | Quando movido | Cria tarefa "Acompanhar" (FOLLOW UP 01/02/03) | — |
| Follow-up 24h / 3d / 7d / 15d / 20d… | Depois de 1 dia / 72h / 96h / 120h… | Altera a etapa do lead para o próximo follow-up | — |
| Follow-up (qualquer) | Mensagem recebida em qualquer canal (pausa de 5 min) | Altera etapa para **Respondeu Follow Up** | — |
| Follow-up 15d, 45d, 60d, 90d | Quando movido | Salesbot "Follow-up Nd – Dr Thiago – <segmento>" (Abdômen Fem, Abdômen Masc, Tórax, Braços, Glúteos, Facial), janela **seg–sáb 09:00–19:00** | Segmento do lead |
| Compareceu e fechou procedimento | Depois de 5 minutos | Move o lead para o funil **Dr. Thiago Pós Venda → Base de Clientes** | — |
| Sem retorno / Encerrado | Quando movido ou criado | Salesbot **Bot Fechar Conversa Perdido** | — |
| AGENDADO | Quando movido para esta etapa | **Webhook** para o n8n (fluxo de agendamentos) | Nenhuma |

**Não verificado:** o conteúdo dos Salesbots **Distribuição** e **Entrada Thiago** (se enviam mensagem, se movem de etapa ou só atribuem). Aberto como pendência (§7).


**Verificado por eventos em 01/12/2026 (janela 17/11–01/12, funil `13296523`, via fluxo [`dTNix9KKGNyBi7IU`](https://n8n.srv2164786.hstgr.cloud/workflow/dTNix9KKGNyBi7IU), só GET; a tela do Automatize segue ilegível pela API):**
- Entrada em **Follow-up 24h** (`108496759`): 71 eventos, **todos** vindos de Em Conversa e **todos feitos por usuário** (69 por `14920695`, 2 por `16045212`), nenhum por robô (`created_by = 0`). **Nenhuma automação move o lead para Follow-up 24h: é movimento manual** (ou de integração que usa o usuário `14920695`: não distinguível).
- Depois de dentro, a cadeia anda sozinha (robô, `created_by = 0`): FUP 15d→20d (23), 30d→45d (79), 3d→7d (2), 7d→15d (3), 20d→30d (5), e retorno a "Respondeu Follow Up" quando o lead responde (14).
- Atendimento IA → Em Conversa: 82 movimentos, todos por `14920695` (manual ou integração). Leads de entrada → Atendimento IA: 65, por robô.
- **Leads parados:** Em Conversa tem leads sem atualização desde **21/10/2026**; Atendimento IA, desde **18/11/2026**. Esses nunca entram na cadeia de follow-up.
- Conclusão: a SDR tem razão. Falta uma regra automática (ex.: Em Conversa sem resposta por X horas → Follow-up 24h). **Não criada: depende de ordem do Eduardo e do prazo X.** Conteúdo exato das regras do Automatize continua não verificado (print).


**Etapas do funil da Dra Fernanda `14055675` (Verificado 02/12/2026):** `108496147` Incoming leads, `113687404` Fazer Follow Lead Perdido, `108496151` Em atendimento / Qualificação, `112620772` Em CONVERSA, `108496243` aguardando pgto consulta, `112181024` Qualificado, `108496431` AGENDADO, `113775592` CONFIRMADO, `112181040` Não compareceu, `112181044` Não fechou na Consulta, `108496155`…`113180508` FOLLOW UP 01 a 09, `112181688` Respondeu Follow Up, `108496439` NEGOCIAÇAO FUTURA. Lista completa de todos os funis: `GET /api/v4/leads/pipelines`.

**Limites da API descobertos em 02/12/2026:** (1) disparar dezenas de GET de uma vez no n8n dá erro por limite de requisições do Kommo: usar `Batching` no nó HTTP (1 por vez, 600 ms). (2) `GET /events?filter[type][0]=incoming_chat_message&filter[entity][0]=lead&filter[entity_id][k]=<id>` devolve **204 vazio** para leads de WhatsApp: **não deu para ler quantidade ou data das mensagens recebidas pela API**. (3) `GET /leads?filter[id][k]=...` aceita lotes de 60 ids sem problema. (4) Dos 332 leads da aba Conversas, 3 não existem mais no Kommo (`56326444`, `56421255`, `56594455`), um deles marcado `4. Consulta Paga` na planilha.

### 2.7.1 Follow-up automatizado (FUP): mensagens e vídeos (PARCIAL)
> **Atualização 20/11/2026:** o **Drive de arquivos do Kommo** é legível pela API e os vídeos foram baixados e transcritos. Inventário, transcrições e limites em [`kommo-videos-contour-clinique.md`](kommo-videos-contour-clinique.md); roteiros padronizados para outros médicos em [`roteiros-videos-medicos.md`](roteiros-videos-medicos.md). **Ainda não localizados:** os vídeos de 0:54 (Dr Thiago) e 0:22 (Dra Fernanda) vistos no celular. **Segue sem leitura:** qual Salesbot envia qual vídeo.

O Eduardo observou **pelo celular** (WhatsApp, lado do lead) que o fluxo de follow-up automatizado **envia vídeos** e mensagens. O que se sabe pelas telas do Kommo: os bots `Follow-up 15D / 45D / 60D / 90D – Dr Thiago – <segmento>` (Abdômen Fem, Abdômen Masc, Tórax, Braços, Glúteos, Facial) e `Follow-up 20D – Dr Thiago (Dra Fernanda)`, `Follow-up 30D` e `90D – Dr Thiago` disparam ao mover o lead para a etapa, em janela **seg–sáb 09:00–19:00**, e os follow-ups de 24h, 3 e 7 dias criam tarefas "Acompanhar" e movem o lead por tempo.

**Falta registrar** (o Eduardo vai enviar os vídeos/prints do celular): por etapa de FUP, a sequência exata de mensagens, o texto, quais vídeos são enviados (nome do arquivo, duração, onde estão hospedados no Kommo), intervalos entre as mensagens e o que o bot faz quando o lead responde. Preencher a tabela abaixo quando chegar:

**Sequência observada no celular do Eduardo em 20/11/2026** (prints do WhatsApp, conversa com o contato **"Clinica Medica Contour Comercial"**, visão do lead). Qual bot/etapa do Kommo gerou cada mensagem **não foi identificado**: o mapeamento abaixo é só pelo que chegou e pela data.

| # | Data / hora | Quem | Tipo | Conteúdo | Observação |
|---|---|---|---|---|---|
| 0 | 21/10/2026 | Sistema | Aviso | "Esta empresa usa um serviço seguro da Meta para gerenciar esta conversa." | Aviso padrão do WhatsApp |
| 1 | 05/11/2026 16:35 | Lead | Texto | "Olá" | Mensagem inicial do lead |
| 2 | 05/11/2026 16:44 | Atendimento | Texto | "Olá, bom dia! Tudo bem? 😊 Sou a Kevelyn, assistente da Le Contour. Para eu te orientar melhor, me conta: qual é a sua principal queixa corporal ou facial hoje?" | Resposta ~9 min depois. Persona **"Kevelyn, assistente da Le Contour"**. Não sei se é bot, Agente de IA ou pessoa |
| 3 | 13/11/2026 17:48 | Atendimento | **Vídeo 0:54** + texto | Vídeo do **Dr Thiago** sentado à mesa de mármore. Texto: "Se esse também é o seu sonho, nós podemos te ajudar! Às vezes, tudo começa com a decisão de dar o primeiro passo em direção ao que você deseja. O que acha de começarmos a transformar esse objetivo em um plano para você?" | **8 dias** depois da mensagem 2 (sem resposta do lead). Vídeo formato vertical |
| 4 | "Quarta-feira" (provável 18/11/2026) 17:49 | Atendimento | **Vídeo 0:22 (HD)** + texto | Vídeo de resultado facial com legenda "Você é detalhista no que faz, né? Nasceu pra isso!". Texto: "Oiee! 💗 Você sabia que aqui na clínica também cuidamos da parte facial? 😍 Olha esses resultados lindos de pacientes que fizeram a harmonização Full Face com a **Dra. Fernanda**! Ela faz um planejamento personalizado para valorizar os traços de cada pessoa ✨ Me conta, você já pensou em fazer algo para realçar…" (texto cortado no print) | ~5 dias depois da mensagem 3. Dia da semana é inferido (13/11/2026 é sexta) |

Observações:
- Os horários das mensagens 3 e 4 (17:48 e 17:49) são quase iguais, o que sugere envio por automação com hora fixa de disparo, mas a janela configurada nos bots é seg–sáb 09:00–19:00 (ver acima): **conferir**.
- O vídeo 4 apresenta a **Dra Fernanda** numa conversa do funil do Dr Thiago (ou de um lead sem segmento definido). **Confirmar com o Eduardo se isso é intencional** antes de replicar.
- Faltam: o **resto do texto da mensagem 4**, as mensagens seguintes, o **nome do arquivo e o local de hospedagem de cada vídeo** no Kommo, e qual bot/etapa envia cada um. O Eduardo vai mandar mais material.

| Etapa / Bot | Segmento | Msg / vídeo | Texto ou nome do vídeo | Espera | Observação |
|---|---|---|---|---|---|
| _a preencher a partir do Salesbot (prints dos bots)_ | | | | | |

### 2.8 Fontes de lead e canais (Visto em print)
- WhatsApp **Dr Thiago V** (WhatsApp Lite, número `5511942946718`, source_id `23084963`).
- Segundo canal WhatsApp: `5511943406884` (widget).
- Facebook (lead ads nativo do Kommo): aparece no menu lateral, **estado de conexão Não verificado**.
- **Agente de IA** do Kommo "Clínica Médica Contour assistente de suporte": **Desativado** (Visto em print). Não atua.

**Metadados do anúncio na mensagem (Verificado em 11/12/2026, execução n8n `55966`, lead `57376417`):** o webhook `unsorted.add` de WhatsApp (canal **WhatsApp Lite**, `com.amocrm.amocrmwa`) traz só nome, telefone, `chat_id`, texto, `source_id` `23084963` e `pipeline_id`. **Não traz nenhum dado do anúncio** (sem `referral`, `ad_id`, `ctwa_clid`, `source_url`, `headline`). Os campos de rastreamento do lead (Meta Ads ref/fonte/ID criativo/campanha/conjunto/anúncio, UTMs, fbclid, ttclid…) ficam vazios (0 de 18) porque o Kommo não recebe esse dado pelo WhatsApp Lite. **Não verificado:** se o lead lido por `GET /api/v4/leads/<id>` tem algo a mais.

### 2.9 Webhooks configurados no Kommo (Visto em print / documentado)
| Onde | Evento | URL de destino |
|---|---|---|
| Funil `13296523`, etapa Atendimento IA | Criado / movido para a etapa | Ver `clientes/drthiago.md` §5 (conferir qual URL cada um usa: o guia lista a de Conversas) |
| Funil `13296523`, etapa AGENDADO | Movido para a etapa | `https://n8n.srv2164786.hstgr.cloud/webhook/drthiago-geral-kommo-sheets-agendamentos` |
| Integrações → Web hooks (conta) | Lead de entrada adicionado | `https://n8n.srv2164786.hstgr.cloud/webhook/drthiago-whatsapp-kommo-sheets-conversas` |

> Observação: o guia do cliente descrevia o gatilho de Conversas como "lead não triado" (`unsorted.add`). O Eduardo confirmou em 20/11 que os gatilhos que mandam para a aba Conversas disparam em **Atendimento IA**. Conferir qual dos dois está ativo antes de mexer.

**Webhooks de conta lidos pela API em 30/11/2026 (`GET /api/v4/webhooks`, Verificado):**
| ID | Destino | Eventos | Criado / alterado |
|---|---|---|---|
| `47542208` | n8n `.../webhook/drthiago-whatsapp-kommo-sheets-conversas` | `add_unsorted` (lead de entrada adicionado), ativo | 10/11 / 16/11 |
| `47544688` | `app.zaleagenteia.com/api/webhook/kommo-lead/...` (Zale Agente IA; token da URL não registrado) | `add_lead`, `status_lead`, ativo | 13/11 |

- O webhook da **Zale** recebe todo lead novo e toda mudança de etapa da conta. **Não estava documentado; o que a Zale faz com isso não foi verificado.**
- Confirmado: o webhook de Conversas da conta é de **lead de entrada** (`add_unsorted`).
- **`/webhooks` não lista os webhooks de etapa do funil digital** (ex.: AGENDADO). Para provar que disparam, usar eventos: `GET /api/v4/events?filter[type][0]=lead_status_changed&filter[created_at][from]=<ts>&filter[value_after][leads_statuses][0][pipeline_id]=13296523&filter[value_after][leads_statuses][0][status_id]=108496639` (Verificado: devolve a entrada em AGENDADO com `created_by`).

### 2.10 Usuários do Kommo (Verificado em 30/11/2026, `GET /api/v4/users`)
| ID | Nome |
|---|---|
| `14920695` | Heloisa (responsável padrão dos leads, ver §2.6) |
| `16045212` | Daniela |
| `16069763` | Contour Comercial |
| `16161388` | Diaine Fernandes |

Luila e May (tags) **não aparecem como usuários**. Rodízio de atendentes: não verificado (está nos Salesbots).

## 3. Planilha Central (Verificado)
Planilha única do cliente. Abas relevantes:

| Aba | Conteúdo | Quem escreve |
|---|---|---|
| `Conversas Iniciadas 💬` | Data, entity_id, chat_id, contact_id, autor_id, Nome, Mensagem, Telefone, Agendado, Status, Abrir Conversa. ~2.000 linhas | n8n (A–H). Agendado, Status e link: equipe/fórmulas |
| `Agendamentos 📅` | Data, Nome, Telefone, entity_id | n8n |
| **`Lead Instant Form 👥`** | id (`l:...`), created_time, ad_id, ad_name, adset_id/name, campaign_id/name, form_id, form_name, is_organic, platform, 2 perguntas do formulário, full_name, phone_number (`p:+55...`), lead_status. **1 linha, que é o lead de teste da Meta** | Quem escreve nessa aba: **Não verificado** |
| `Leads Landing Page 👥` | Nome, Email, Telefone, Médico, Especialidade, UTMs, fbc, fbp, MQL, Compras… | Integração da LP |
| `Compras 🛒`, `Meta Ads 📥`, `Controle \| Criativos 🎴`, `Páginas 🖥️`, `Links Trackeados 🔗`, `Budget \| Tráfego 💰`, `FSE \| Planilhamento …`, `Swipe File`, `Lista \| Aplicações 👥` | Controle de marketing | Equipe / integrações |

A conta de serviço do Google (`automations@gen-lang-client-0448992217.iam.gserviceaccount.com`) é **Editora** da planilha. Chave para cruzar abas: **`entity_id` = lead_id do Kommo**.

## 4. n8n

### 4.1 Fluxos (Verificado)
| Nome | ID | Status | Faz |
|---|---|---|---|
| `Flow \| DrThiago \| WhatsApp \| Kommo > Sheets - Registra conversas iniciadas do Instagram` | `qPWy230Z8Cw5N8Uj` | Publicado | Webhook → (sem filtro de frases desde 15/12/2026) → 1 linha por telefone na aba Conversas |
| `Flow \| DrThiago \| Geral \| Kommo > Sheets - Registra leads agendados` | `iK9iVYgAMyxVUUyU` | Publicado | Webhook de AGENDADO → busca lead/contato na API → aba Agendamentos |
| `Flow \| DrThiago \| Geral \| Manual > Sheets - Regrava agendados sobrescritos (uso único)` | `PCyRC8FsN6p1q9Qw` | Já executado | Pode ser apagado |
| `Flow \| DrThiago \| Geral \| Manual > Kommo - Diagnostica webhook de Agendado (leitura, uso único)` | `OCbnlcyJc6oGymSC` | **Inativo, criado em 30/11/2026** | **Usar este para diagnóstico:** 4 GET (webhooks, leads em AGENDADO, entradas em AGENDADO, usuários) |
| `Flow \| DrThiago \| Geral \| Manual > Kommo - Diagnostica movimentação de etapas e follow-up (leitura, uso único)` | `dTNix9KKGNyBi7IU` | **Inativo, criado em 01/12/2026** | Só GET: eventos de mudança de etapa (quem moveu), entradas em Follow-up 24h, leads mais antigos em Atendimento IA e Em Conversa |
| `Flow \| DrThiago \| Geral \| Manual > Kommo - Lê etapa dos leads da mensagem padrão (leitura, uso único)` | `sIXaaPGM84vxjrSo` | **Inativo, criado em 02/12/2026** | Só GET: `GET /leads?filter[id][k]=...` em lotes de 60 ids (332 leads da aba Conversas Iniciadas) → etapa, tags, campos. **Pode ser apagado** |
| `Flow \| DrThiago \| Geral \| Manual > Kommo - Lê mensagens recebidas dos leads da mensagem padrão (leitura, uso único)` | `RHN1lLJFLGRSDtuk` | **Inativo, criado em 02/12/2026** | Só GET: `GET /leads/pipelines` (nomes de todas as etapas) e tentativa de `GET /events?filter[type][0]=incoming_chat_message`. **Pode ser apagado** |
| `Flow \| DrThiago \| Lead Ads \| Manual > Kommo - Lê estrutura (uso único)` | `2cqdDHyFGAZOu0lz` | **Inativo, criado em 20/11/2026. Não executar: tem nós desativados de escrita (POST de lead fictício)** | Só GET no Kommo: funis, etapas, campos, tags, leads recentes. **Pode ser apagado** |

### 4.2 Data tables (Verificado)
`Frases da Primeira Mensagem` (`R6S6DOuurjZMzzho`), `Conversas registradas (anti-duplicata)` (`rl3pVO73UzAPoMmP`), `Agendamentos registrados (anti-duplicata)` (`6EpypQN05XhKHaAw`), `Payloads do Agendado (histórico)` (`8M8KvwbZrkxyxN8B`).

### 4.3 Credenciais (só nomes)
- `Cred | DrThiago | Kommo API - contourculptclinique (Bearer)` (`PmUQ0wuZMqEO5hMV`): **usar esta**.
- `Cred | DrThiago | Kommo API - contourculptclinique` (Header Auth, `Cgo9FqhIAFVTFu5O`): obsoleta (401), apagar à mão.
- Google: `Cred | ESM | Google Service Account account` (`6deuhYvp4Sfr43Qc`), compartilhada.

### 4.4 Fluxo de leitura da estrutura
Reaproveitável em qualquer conta: [`2cqdDHyFGAZOu0lz`](https://n8n.srv2164786.hstgr.cloud/workflow/2cqdDHyFGAZOu0lz). Faz 6 `GET`:
`/api/v4/leads/pipelines`, `/api/v4/leads/custom_fields`, `/api/v4/contacts/custom_fields`, `/api/v4/leads/tags?limit=250`, `/api/v4/leads?filter[pipeline_id]=<id>&with=contacts&limit=100&order[created_at]=desc`, `/api/v4/leads/unsorted?filter[pipeline_id]=<id>&limit=50`.
O **Salesbot e as automações não são legíveis pela API**: só pela tela (Automatize) ou por print.

## 5. Integração Lead Ads → Kommo (PUBLICADA em 23/11/2026)

> **23/11/2026:** o fluxo `ZOpMsL7IrL8w1wKo` foi **publicado por ordem do Eduardo**, com `DATA_CORTE` = 23/11/2026 10:36 (-03:00). Os itens (1) apagar lead/contato de teste, (2) conferir a fonte Facebook e (3) teste com número real do checklist abaixo **não foram feitos** antes de ligar. Risco aberto: lead duplicado se a fonte Facebook do Kommo estiver ligada ao Form 001, e possível WhatsApp automático de bot de entrada. A campanha Lead Ads foi publicada no mesmo dia (ver `clientes/drthiago.md`).

**Fluxo construído em 20/11/2026 (INATIVO):** [`Flow | DrThiago | Lead Ads | Sheets > Kommo - Cria lead de entrada de quem não iniciou conversa`](https://n8n.srv2164786.hstgr.cloud/workflow/ZOpMsL7IrL8w1wKo) (`ZOpMsL7IrL8w1wKo`), tabela de controle `EbiBgy55PbLmHgmh`. Decisões do Eduardo: espera de **5 min**, destino **Leads de entrada**, fonte = aba `Lead Instant Form 👥` (o Lead Ads grava lá em tempo real). Formulário real: `DrThiago - Form 001` (`f:1887461179334504`), perguntas "Qual procedimento você tem interesse?" e "Quando você pretende realizar o procedimento?".

**Resultado do teste real com lead fictício (20/11/2026, lead `56589051`, contato `53863081`, telefone inexistente `+5500900000000`):**
- `POST /api/v4/leads/unsorted/forms` respondeu `202`; o lead foi criado em Leads de entrada com Origem = Trafego, Profissional = Dr. Thiago, texto no campo "Queixa / Área de Interesse" e a tag `Lead Ads - Recuperar` (tag nova, id `324739`).
- **No mesmo segundo os robôs de entrada agiram:** o lead foi movido de **Leads de entrada para Atendimento IA** (2 eventos de mudança de etapa), recebeu a tag de atendente **`Heloisa`** (rodízio) e responsável `14920695`. Conclusão: **Distribuição = tag de atendente em rodízio; Entrada Thiago = move para Atendimento IA** (inferido dos eventos; os passos dos bots continuam não lidos). O lead chega ao time **já em Atendimento IA**, como os de WhatsApp e da landing page.
- **Nenhuma nota, tarefa ou mensagem apareceu nos eventos do lead.** Não dá para saber se um número real receberia WhatsApp de algum bot (o número fictício não tem conversa). **Não verificado.**
- O fluxo de Conversas **recebeu 5 avisos** do Kommo (o primeiro `unsorted.add`, com `category: forms`, sem mensagem) e **descartou todos** em ~20 ms, sem gravar na planilha. Isto também confirma que o **webhook de lead de entrada da conta aponta para a URL de Conversas**.
- Busca de contato por telefone: `GET /api/v4/contacts?with=leads&query=<telefone>` acha o contato tanto pelo número completo (`5511...`) quanto pelos 9 últimos dígitos (o Kommo guarda `+55...`); número inexistente devolve **204 sem corpo**.
- **Lead de teste e contato precisam ser apagados à mão no Kommo** (a API usada não apaga). A tag `Lead Ads - Recuperar` fica criada.

**25/11/2026 (padronização):** as respostas do formulário ficam **sempre no campo Queixa / Área de Interesse** (`2613405`). Lead novo: o fluxo cria já com o texto. Lead que já existia (mandou mensagem antes): o fluxo lê o lead e grava o mesmo bloco no campo (acrescenta no fim se já houver texto; não duplica se já tem o `ID Lead Ads`). Não cria mais nota. Leads anteriores a essa data com `resultado = ja_existia_no_kommo` ficaram só com a nota. **Não verificado em lead real.**

**Antes de ligar (checklist):** (1) apagar o lead e o contato de teste; (2) conferir em Kommo → fontes se a fonte **Facebook** (Lead Ads nativo do Kommo) está conectada ao mesmo formulário: se estiver, o lead entraria duas vezes; (3) teste final com **o número do próprio Eduardo** para ver se algum bot manda WhatsApp ao lead; (4) trocar `DATA_CORTE` no nó `Selecionar linhas prontas`; (5) ordem expressa do Eduardo para **publicar**.

**Estado em 20/11/2026 e próximos passos (para retomar em outra conversa):**
- Estudo do Kommo **concluído** (§2, §2.7.1 e [vídeos](kommo-videos-contour-clinique.md)). Nada de Lead Ads foi criado, ligado ou publicado.
- **Faltam antes de construir:** (1) conteúdo dos Salesbots Distribuição e Entrada Thiago (se mandam mensagem ou movem etapa); (2) as 2 perguntas do formulário (colunas M e N da aba `Lead Instant Form 👥`) e quem escreve nessa aba; (3) prazo de espera (proposto: 15 min); (4) onde o lead recuperado deve cair (proposto: Leads de entrada do funil `13296523`, tag `Lead Ads - Recuperar`).
- **Ordem de construção acordada:** fluxo novo **inativo** na pasta `DrThiago` → teste com o lead de teste da Meta e **telefone fictício** → mostrar ao Eduardo o que o Kommo fez com o lead → só ligar com ordem dele → atualizar `clientes/drthiago.md`.
- Faltam ainda (itens do checklist acima): teste com número real, verificação da fonte Facebook, `DATA_CORTE`, ordem de publicar.
- Ferramentas já prontas: credencial Bearer do Kommo no n8n, fluxo de leitura `2cqdDHyFGAZOu0lz` (apagar no fim), padrão de anti-duplicata e `Use Append`.
Regras decididas com o Eduardo em 20/11/2026:
1. O formulário permite iniciar mensagem. **Quem iniciar a mensagem não pode virar lead duplicado.**
2. Quem **não** enviar mensagem precisa aparecer no Kommo para ser recuperado.
3. Ainda **não ligar nem finalizar**: primeiro entender a estrutura para não quebrar nada.

Desenho proposto (aguardando confirmação):
- Fluxo agendado lê a aba `Lead Instant Form 👥`; controle anti-duplicata por `id` (`l:...`).
- Espera ~15 minutos após `created_time`; então busca o telefone no Kommo.
- Achou lead criado depois do preenchimento: não cria nada, só registra no controle.
- Não achou: cria o lead em **Leads de entrada** do funil `13296523`, tag **`Lead Ads - Recuperar`** (não usar `LP - Dr Thiago`, que aciona o Beehive), com campanha, conjunto, anúncio e respostas do formulário.
- Cuidados: `phone_number` vem como `p:+55…` (normalizar); os robôs de entrada rodam em todo lead criado ali; os webhooks de Conversas só gravam mensagens com as frases do anúncio, então um lead sem mensagem é descartado.
- Possível mapeamento (a confirmar com as perguntas do formulário): procedimento → campo `Procedimento de Interesse` / `Segmento Follow-up`; origem → campo `Origem = Trafego`; campo `Profissional = Dr. Thiago`; IDs do Meta → campos `Meta Ads ID do anúncio/conjunto/campanha`.

## 6. Riscos conhecidos
- Conta com **dois profissionais**: um filtro errado de funil grava lead no da Dra Fernanda.
- **Salesbots de entrada** rodam em todo lead criado, inclusive por API. Conteúdo não verificado.
- **Duplicatas**: o Kommo está sem controle de duplicatas.
- Envio simultâneo de webhooks sobrescreve linhas se o Sheets não usar **Use Append** (já corrigido, ver `padrao-n8n.md`).
- O webhook de AGENDADO só manda IDs (sem nome, telefone, etapa): é preciso consultar a API.

## 7. Pendências de verificação
- [ ] Abrir os Salesbots **Distribuição** e **Entrada Thiago** (Salesbot) e documentar os passos.
- [ ] Documentar as mensagens e **vídeos do follow-up automatizado** (§2.7.1), a partir do material que o Eduardo vai mandar pelo celular.
- [ ] Documentar os demais bots: `LP - Dr Thiago (Beehive) 2`, `Bot Fechar Conversa Perdido` e os de follow-up por segmento.
- [ ] Mapear como o rodízio de atendentes é feito (usuários já em §2.10; Luila e May não são usuários).
- [ ] Descobrir o que o webhook da Zale (§2.9) faz com os leads.
- [ ] Confirmar quem escreve na aba `Lead Instant Form 👥` e as 2 perguntas do formulário (colunas M e N).
- [ ] Confirmar que URL cada webhook de Atendimento IA usa.
- [ ] Confirmar se a fonte "Facebook" do Kommo está conectada e se cria leads por conta própria (risco de duplicar com o n8n).
- [ ] Apagar os fluxos de uso único e a credencial obsoleta.

## 8. Histórico
| Data | Mudança |
|---|---|
| 01/12/2026 | Diagnóstico por eventos: entrada em Follow-up 24h é manual; leads parados em Em Conversa (desde 21/10) e Atendimento IA (desde 18/11). Criado o fluxo `dTNix9KKGNyBi7IU` |
| 30/11/2026 | Lidos webhooks da conta, usuários e eventos de AGENDADO; criado o fluxo de diagnóstico `OCbnlcyJc6oGymSC`. Webhook da Zale descoberto |
| 20/11/2026 | Levantamento completo do Kommo (funis, etapas, campos, tags, amostra de leads) pelo fluxo de leitura. Criado este manual |
