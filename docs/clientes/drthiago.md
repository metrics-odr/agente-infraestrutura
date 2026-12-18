# Dr Thiago Virgili

Atualizado em 20/11/2026. **Estado completo do Kommo: [Manual de Infraestrutura](../manual-infraestrutura-kommo-drthiago.md). Como replicar: [Manual de Implementação](../manual-implementacao-kommo.md).**

## 0. Instruções para o agente (ordem do Eduardo, 30/11/2026)
- **Eu tenho acesso ao Kommo deste cliente pelo n8n** (credencial Bearer `PmUQ0wuZMqEO5hMV`; só o nome fica aqui, o valor nunca). Quando o Eduardo perguntar se uma automação funciona ou por que o dashboard está zerado, **não parar no n8n**: verificar também o Kommo (somente GET) e só então responder.
- **Ordem de diagnóstico de qualquer automação deste cliente:** (1) fluxo publicado? (2) data table de histórico (`8M8KvwbZrkxyxN8B`): quando chegou o último payload? (3) Kommo: houve evento depois disso? (4) planilha. A lista de execuções do n8n **não serve de prova** (ver 0.1).
- **Fluxo de diagnóstico pronto:** [`OCbnlcyJc6oGymSC`](https://n8n.srv2164786.hstgr.cloud/workflow/OCbnlcyJc6oGymSC) (só GET, manual). Lê webhooks da conta, leads hoje em AGENDADO, entradas em AGENDADO desde uma data (editar o timestamp `filter[created_at][from]` na URL) e usuários. Executar com `execute_workflow` em modo `manual` e ler com `get_workflow_execution` + `includeData`; a saída estoura o limite, então salvar o JSON e filtrar com python.
- **Todo o setup do cliente deve estar neste arquivo e no [manual do Kommo](../manual-infraestrutura-kommo-drthiago.md).** Se eu tiver que descobrir de novo algo que não estava registrado, registrar aqui no mesmo dia (0.1).
- Nada de escrita no Kommo sem ordem: leads, tags e etapas só por pedido explícito. Funis da Dra Fernanda: nunca.

### 0.1 O que precisei refazer em 30/11/2026 por não estar registrado
| O que faltava | Como resolvi | Onde ficou registrado |
|---|---|---|
| Fluxo de leitura do Kommo reaproveitável: o único (`2cqdDHyFGAZOu0lz`) tem nós desativados de **escrita** (POST de lead fictício) e não lê webhooks nem eventos | Criei `OCbnlcyJc6oGymSC` com 4 GETs. **Usar este, não o antigo** | Instruções acima, §5 |
| `get_data_table_rows` exige `projectId` | `srRTMbP5mWVNIiQr` | Já estava em `setup-geral.md`; reforçado aqui |
| Retenção de execuções do n8n: ~3,5 dias (fluxos de 1 min geram ~10 mil execuções); execuções de webhook antigas somem | Provar o último evento pela data table de histórico | Instruções acima |
| `GET /api/v4/webhooks` lista só webhooks **da conta**; o webhook de etapa (AGENDADO) não aparece | Provar o disparo pelo evento `lead_status_changed` em `GET /api/v4/events` | Manual do Kommo §2.9 |
| Usuários do Kommo (IDs) | `GET /api/v4/users` | Manual do Kommo §2.10 |
| `createdAt` das data tables está em UTC; `recebido_em` está em Brasília | Converter com `TZ=America/Sao_Paulo date -d @ts` | Esta nota |

## 1. Resumo
| Item | Valor |
|---|---|
| Campo `Cliente` no padrão | `DrThiago` |
| Status | Ativo |
| Funis | `WhatsApp` · `Geral` |
| Pasta no n8n | [`DrThiago`](https://n8n.srv2164786.hstgr.cloud/projects/srRTMbP5mWVNIiQr/folders/YRtSf5VPUy0aOp7Q/workflows) (`YRtSf5VPUy0aOp7Q`) |
| Briefing | A preencher |
| Conta Google dona da planilha | `drthiagovirgili.coprod@gmail.com` |

## 2. Funis

### 2.1 WhatsApp
| Item | Valor |
|---|---|
| Origem do lead | Anúncio no Instagram → mensagem pronta no WhatsApp → Kommo (lead não triado) |
| Métrica principal | Conversa iniciada (1 por telefone) |
| Campanhas Meta | A preencher |
| Fluxos n8n | [`Flow \| DrThiago \| WhatsApp \| Kommo > Sheets - Registra conversas iniciadas do Instagram`](https://n8n.srv2164786.hstgr.cloud/workflow/qPWy230Z8Cw5N8Uj) |
| Abas da planilha | [`Conversas Iniciadas 💬`](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit#gid=718101807) |
| Regras | **Desde 15/12/2026 entra TODA conversa nova, qualquer mensagem inicial** (filtro de frases removido, ordem do Eduardo). 1 linha por telefone (só conversas NOVAS; mensagens seguintes da mesma conversa não gravam). Só lê `unsorted.add`: lead criado por outro caminho (Manychat, manual, já dentro de funil) não chega |

(Histórico, não usado mais desde 15/12/2026) frases atuais: `Olá! Vim do Instagram e queria agendar uma consulta com Dr. Thiago`, `Olá! Posso ter mais informações sobre isso?`, `Olá! Posso ter mais informações sobre a consulta?` (as duas últimas adicionadas em 16/11 depois que o anúncio mudou de mensagem). **Para trocar a mensagem do anúncio, editar a tabela de frases** ([Data tables](https://n8n.srv2164786.hstgr.cloud/home/datatables)) (não precisa republicar o fluxo).

### 2.2 Geral (etapas do Kommo, todos os leads)
| Item | Valor |
|---|---|
| Origem do lead | Lead movido para a etapa **AGENDADO** no Kommo (qualquer origem) |
| Métrica principal | Agendamento (1 por lead) |
| Campanhas Meta | Todas (não filtra origem) |
| Fluxos n8n | [`Flow \| DrThiago \| Geral \| Kommo > Sheets - Registra leads agendados`](https://n8n.srv2164786.hstgr.cloud/workflow/iK9iVYgAMyxVUUyU) |
| Abas da planilha | [`Agendamentos 📅`](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit#gid=439827908) |
| Regras | Payload bruto guardado no histórico antes de tudo. 1 linha por lead. Nome e telefone vêm da API do Kommo (lead com contatos, depois contato: `name` e campo `PHONE`); se a API falhar, da aba Conversas pelo `entity_id`; sem nenhum dos dois entra só com Data e entity_id. Ligado à credencial Bearer e publicado em 17/11/2026 |

## 3. Contas e sistemas
### 3.1 Meta Ads
| Item | Valor |
|---|---|
| Business (BM) | A preencher |
| Conta(s) de anúncios | A preencher (não está em `contas.md`) |
| Pixel | A preencher |
| Página / Instagram | A preencher |

### 3.2 CRM (Kommo)
| Item | Valor |
|---|---|
| Conta | [https://contourculptclinique.kommo.com](https://contourculptclinique.kommo.com) (subdomínio `contourculptclinique`, também `.amocrm.com`), account ID `36177499` · [Integrações e Web hooks](https://contourculptclinique.kommo.com/settings/widgets/) |
| Pipeline das conversas | [`13296523`](https://contourculptclinique.kommo.com/leads/pipeline/13296523) |
| Etapas relevantes | `AGENDADO` (ID a confirmar: o webhook não envia `status_id`) |
| Canal WhatsApp | `5511942946718`, "Dr Thiago V" (WhatsApp Lite do Kommo), source_id `23084963` |
| API | Token de longa duração (integração privada "n8n"), credencial `Cred \| DrThiago \| Kommo API - contourculptclinique (Bearer)`. A API responde `application/hal+json`: nos nós HTTP usar Response Format = JSON, senão o n8n entrega o corpo como texto em `$json.data` |

## 4. Planilhas
| Planilha | Link / ID | Compartilhada com a conta de serviço? |
|---|---|---|
| [`Dr Thiago \| Planilha Central`](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit) (`1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk`) | Sim, Editor ([e-mail da conta de serviço](../setup-geral.md#2-google-conta-de-serviço)) |

| Aba | Colunas (ordem) | Quem preenche |
|---|---|---|
| [`Conversas Iniciadas 💬`](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit#gid=718101807) | Data, entity_id, chat_id, contact_id, autor_id, Nome, Mensagem, Telefone, Status | n8n preenche A–H. **Status (I) é da equipe: o n8n não mexe** |
| [`Agendamentos 📅`](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit#gid=439827908) | Data, Nome, Telefone, entity_id | n8n |

Chave para cruzar abas: **`entity_id` = lead_id do Kommo**. Na aba Conversas, `entity_id` e `contact_id` têm o mesmo valor (herança do Make).

## 5. Ativos no n8n (inventário único deste cliente)
### Fluxos
| Nome | ID | Webhook de produção | Onde está configurado na origem | Status |
|---|---|---|---|---|
| [`Flow \| DrThiago \| WhatsApp \| Kommo > Sheets - Registra conversas iniciadas do Instagram`](https://n8n.srv2164786.hstgr.cloud/workflow/qPWy230Z8Cw5N8Uj) | `qPWy230Z8Cw5N8Uj` | `https://n8n.srv2164786.hstgr.cloud/webhook/drthiago-whatsapp-kommo-sheets-conversas` | [Kommo → Configurações → Integrações → Web hooks](https://contourculptclinique.kommo.com/settings/widgets/) (lead não triado). **Conferir se já aponta para cá e não mais para o Make** | Publicado |
| [`Flow \| DrThiago \| Geral \| Kommo > Sheets - Registra leads agendados`](https://n8n.srv2164786.hstgr.cloud/workflow/iK9iVYgAMyxVUUyU) | `iK9iVYgAMyxVUUyU` | `https://n8n.srv2164786.hstgr.cloud/webhook/drthiago-geral-kommo-sheets-agendamentos` | [Kommo → funil digital](https://contourculptclinique.kommo.com/leads/pipeline/13296523) → etapa AGENDADO → gatilho Webhook "Quando movido para esta etapa", sem condição | Publicado e recebendo |
| [`Flow \| DrThiago \| Lead Ads \| Sheets > Kommo - Cria lead de entrada de quem não iniciou conversa`](https://n8n.srv2164786.hstgr.cloud/workflow/ZOpMsL7IrL8w1wKo) | `ZOpMsL7IrL8w1wKo` | — (agendado a cada 1 min, lê a aba `Lead Instant Form 👥`) | Aba da Planilha Central preenchida pelo Lead Ads em tempo real | **PUBLICADO em 23/11/2026 por ordem do Eduardo.** `DATA_CORTE` = 23/11/2026 10:36 (-03:00): leads anteriores são ignorados. Regras: espera 5 min; 1 por id do Meta; **telefone comparado por DDD + últimos 8 dígitos** (ignora `+55`, máscara e o nono dígito); já tem lead no Kommo (contato confirmado pela mesma chave) ou já está na tabela de conversas registradas = não cria (só nota, quando há lead); falha real na consulta ao Kommo para o fluxo sem registrar; senão cria em Leads de entrada do funil `13296523` com a tag `Lead Ads - Recuperar` |
| [`Flow \| DrThiago \| Geral \| Manual > Kommo - Diagnostica webhook de Agendado (leitura, uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/OCbnlcyJc6oGymSC) | `OCbnlcyJc6oGymSC` | — | Manual, só GET no Kommo | **Reutilizável para diagnóstico** (inativo). Criado em 30/11/2026 |
| [`Flow \| DrThiago \| Geral \| Manual > Meta CAPI - Reenvia Schedule dos 8 agendados sem evento (uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/Jk2HoRaVBrBHFWjh) | `Jk2HoRaVBrBHFWjh` | — | Manual. Lê 8 leads e contatos no Kommo (amocrm.com, só GET) e monta os eventos `Schedule` com a data original | **Executado em 15/12 (execução `69215`): Meta respondeu `events_received: 8`, sem mensagens (fbtrace `A9tL0te43BDMt5ER1zmeWky`); registrado no histórico (id 60).** Não executar de novo. **O nó de envio tem o token do Meta escrito (cópia do nó do fluxo de Agendados): ao trocar o token, apagar este fluxo.** Criado em 15/12/2026 |
| [`Flow \| DrThiago \| Geral \| Manual > Kommo - Origem dos agendados (leitura, uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/0p2AqDlUXEZMzhFO) | `0p2AqDlUXEZMzhFO` | — | Manual, só GET no Kommo (amocrm.com): notas, `source_id` e eventos de 8 leads | Executado em 15/12 (execução `69738`). **Resultado: o Kommo não guarda dado de anúncio** (sem ctwa/referral/ad_id nas notas, eventos ou lead; `source_id` é só o canal WhatsApp `23084963`). Notas voltam vazias (204). Inativo, pode ser apagado |
| [`Flow \| DrThiago \| Geral \| Manual > Kommo - Teste do 403 (leitura, uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/9emawvt67JFO1RXL) | `9emawvt67JFO1RXL` | — | Manual, só GET `/account` (sem token, com token, com token + User-Agent) | **Reutilizável para testar se o token novo funciona.** Inativo. Criado em 13/12/2026 (apagar depois: exclusão no n8n é só à mão) |
| [`Flow \| DrThiago \| Geral \| Manual > Sheets - Regrava agendados sobrescritos (uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/PCyRC8FsN6p1q9Qw) | `PCyRC8FsN6p1q9Qw` | — | — | Já executado. Pode ser apagado |

### Meta Ads: campanha Lead Ads (23/11/2026)
Conta **CA 03 - Dr Thiago Virgili** (`1798165994636924`), BM `1268521450802238`. Página `556646554204800`, Instagram `17841408021639808`. Formulário nativo: `DrThiago - Form 001` (`1887461179334504`).

| Tipo | Nome | ID | Pai | Mídia | Estado |
|---|---|---|---|---|---|
| Campanha | `DRTV \| E2-CAP \| P1-QUENTE \| ABO \| LEAD ADS \| 2026-11-07 \| Endomela \| Teste de Ads` | `52643121054382` | n/a | n/a | Publicada ACTIVE (23/11) |
| Conjunto | AUTO \| Mix PQ (R$ 40/dia, ON_AD, LEAD_GENERATION) | `52643121092182` | `52643121054382` | n/a | Publicado (IN_PROCESS na primeira leitura) |
| Campanha | `DRTV \| E2-CAP \| P1-QUENTE \| CBO \| MSG-SCHEDULE-LEADS \| 2026-12-15 \| Endomela \| Teste de Ads` (OUTCOME_LEADS, CBO R$ 25/dia) | `52649506482782` | n/a | n/a | PAUSADA, vazia (casca ativada por engano na tentativa de publicar). Pode ser excluída |
| Conjunto | AUTO \| Mix PQ \| AD01 (rascunho de Leads) | `52649506618982` | `52649506482782` | n/a | DESCARTADO em 15/12 (com os 2 anúncios) |
| Anúncio | AD02_VID_Endomela | `52643121186182` | `52643121092182` | vídeo `1044854615117310` | Publicado |
| Anúncio | AD03_VID_Endomela | `52643121166382` | `52643121092182` | vídeo `1478868656489026` | Publicado |
| Rascunho descartável | mesma campanha (duplicata pela tela) | `52643109978782` | n/a | sem mídia | Com erro, público errado (Brasil 18-65). Descartar no Gerenciador |

Origem: campanha de mensagem `52640779432782` (2 conjuntos de R$ 20, unidos em 1 conjunto de R$ 40). Público, posicionamentos (Feed, Stories e Reels do Instagram, mantidos por ordem do Eduardo), vídeos, Página e Instagram iguais ao original; muda só destino (WhatsApp → formulário), CTA (Cadastre-se) e otimização (geração de cadastros).

### Data tables
Abrir em [Data tables](https://n8n.srv2164786.hstgr.cloud/home/datatables).

| Nome | ID | Colunas | Para quê |
|---|---|---|---|
| `Table \| DrThiago \| WhatsApp \| Frases da Primeira Mensagem` | `R6S6DOuurjZMzzho` | frase | **Sem uso desde 15/12/2026** (filtro removido) |
| `Table \| DrThiago \| WhatsApp \| Conversas registradas (anti-duplicata)` | `rl3pVO73UzAPoMmP` | chave, telefone, lead_id, registrado_em | Telefones já registrados em Conversas |
| `Table \| DrThiago \| Geral \| Agendamentos registrados (anti-duplicata)` | `6EpypQN05XhKHaAw` | lead_id, telefone, registrado_em | Leads já registrados em Agendamentos |
| `Table \| DrThiago \| Lead Ads \| Leads do formulário registrados (anti-duplicata)` | `EbiBgy55PbLmHgmh` | lead_ads_id, telefone, resultado, kommo_lead_id, registrado_em | Leads do formulário já tratados (`criado_em_leads_de_entrada`, `ja_existia_no_kommo`, `sem_telefone_valido`) |
| `Table \| DrThiago \| Geral \| Payloads do Agendado (histórico)` | `8M8KvwbZrkxyxN8B` | recebido_em, payload | Todo payload bruto da etapa Agendado |

### Credenciais
| Nome | Onde fica | Status |
|---|---|---|
| Google (conta de serviço, compartilhada) | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials), ver [`setup-geral.md`](../setup-geral.md) §2 | Ativa |
| `Cred \| DrThiago \| Kommo API - contourculptclinique (Bearer)` | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials), Bearer Auth, ID `PmUQ0wuZMqEO5hMV` | **Ativa e testada em 17/11/2026** (`GET /api/v4/account` = OK). Token de longa duração da integração privada "n8n" da Kommo (válido até 2031). Ligada aos nós "Buscar lead/contato no Kommo" do fluxo de agendamentos em 17/11/2026 |
| `Cred \| DrThiago \| Kommo API - contourculptclinique` (Header Auth, ID `Cgo9FqhIAFVTFu5O`) | Credenciais do n8n | **Obsoleta**: deu 401 mesmo com o token certo (valor salvo errado). Sem uso em fluxos. Apagar/renomear à mão. Usar a versão Bearer |

## 6. Payloads conhecidos (confirmados com dados reais)
- **Lead novo não triado** ([Web hooks da conta](https://developers.kommo.com/docs/webhooks-general)), JSON aninhado:
  `account{id, subdomain, _links.self}` e `unsorted.add[]{lead_id, created_at, pipeline_id, source_data{name, client.id, data[].text, origin.chat_id}, data.contacts[]{name, custom_fields[PHONE].values[].value}}`.
- **Funil digital, lead movido para AGENDADO** ([doc](https://developers.kommo.com/docs/webhooks-dp)): `application/x-www-form-urlencoded`, user-agent `amoCRM-Webhooks/3.0`. Corpo: `leads[status][0][id]`, `account[id]`, `account[subdomain]`. **Só IDs: sem nome, telefone nem etapa.** Ao marcar "aplicar a todos os leads já nesta etapa", o Kommo manda todos ao mesmo tempo (23 em 1 segundo em 15/11).

## 7. Como testar sem sujar dados reais
- Usar IDs fictícios (`TESTE-...`) ou mensagens sem a frase (são descartadas sem gravar).
- Depois de um teste que grava: apagar a linha na aba e a linha correspondente nas data tables `(anti-duplicata)` e `(histórico)`. **Se o lead de teste for real e ficar no controle, o agendamento real dele será ignorado.**

## 8. Acessos
| Data | O quê | Com quem / qual conta |
|---|---|---|
| 15/11/2026 | [Planilha Central](https://docs.google.com/spreadsheets/d/1EcPFdCtd75HNN8xz4B7UU2KjSSkEYW4MkQRYgQArnRk/edit) compartilhada como Editor | Conta de serviço `automations@gen-lang-client-0448992217.iam.gserviceaccount.com` |
| 15/11/2026 | Token de API do Make (us2, `hooks:read`) | Ambiente da sessão do Claude. **Exposto no chat: apagar** |

## 9. Legado (Make)
- Cenário [`Dr Thiago Conversas`](https://us2.make.com/public/shared-scenario/2aZm6SDRXax/dr-thiago-conversas) na conta do Thiago ([us2.make.com](https://us2.make.com)).
- Webhook "Conversa Nova" (hook `3036546`), data store `kommo_primeira_msg` (`198180`).
- Acesso: o conector Make do Claude está logado na conta do Eduardo e **não enxerga** a conta do Thiago (`Access denied`). Usar a API direta `https://us2.make.com/api/v2/...`, que funciona com a credencial da sessão.
- Cenário está ativo mas **pausado** (`isPaused`), por isso a fila não anda. Último lead real na fila: 15/11 18:33 (frase diferente, descartado). Item vazio em 15/11 20:38 = troca da URL no Kommo.
- A fila de 36 itens foi migrada para o n8n em 15/11 (11 conversas novas gravadas). **Não religar o cenário**: a fila do Make ainda tem os 36 itens e gravaria tudo em dobro.

## 10. Pendências
- [ ] Preencher dados de Meta Ads (BM, conta, pixel, página, campanhas por funil) e incluir o cliente em [`contas.md`](../contas.md).
- [ ] Corrigir a URL do webhook "Lead de entrada adicionado" no Kommo: estava `/webhook/kommo-dr-thiago-conversas` (404). Certo: `/webhook/drthiago-whatsapp-kommo-sheets-conversas`.
- [ ] Remover o gatilho de "lead mudou de etapa" (102536263 → 102536315, duplicado) que aponta para a URL de Conversas (provavelmente no funil digital).
- [ ] Apagar o fluxo criado por engano [`Flow | DrThiago | WhatsApp | Manual > Sheets - Grava conversas perdidas no webhook (uso único)`](https://n8n.srv2164786.hstgr.cloud/workflow/sq78ihYQqMs9BiE1) (nunca executado).
- [ ] Regravar na aba Conversas os leads reais descartados em 16/11 por mensagem fora das frases (conferir execuções com `unsorted[add]` e resultado vazio em "Normalizar conversa").
- [ ] Completar Nome e Telefone das 17 linhas recuperadas em 16/11 (entity_id 56436997 a 56444101).
- [ ] Apagar o token do Make exposto no chat ([us2.make.com](https://us2.make.com) → Profile → API access).
- [ ] Decidir se remove os nós "Buscar lead/contato no Kommo" (sem token não fazem nada).
- [ ] Apagar o [fluxo de uso único](https://n8n.srv2164786.hstgr.cloud/workflow/PCyRC8FsN6p1q9Qw).
- [ ] Limpar testes: linhas `TESTE-APAGAR` e `56433815` (gih) na aba Agendamentos e na tabela de agendamentos registrados.
- [ ] Validar o append atômico com envios simultâneos reais.
- [ ] Localizar no Drive do Kommo (páginas 5+) os vídeos de 0:54 (Dr Thiago) e 0:22 (Dra Fernanda) e saber qual Salesbot envia cada vídeo. Ver [vídeos do Kommo](../kommo-videos-contour-clinique.md).
- [ ] **Lead Ads → Kommo (fluxo `ZOpMsL7IrL8w1wKo` PUBLICADO em 23/11/2026):** ligado por ordem do Eduardo **sem** estes itens do checklist: (a) apagar à mão o lead `56589051` e o contato `53863081` de teste no Kommo; (b) conferir Kommo → Fontes → Facebook (se estiver ligada ao Form 001, o lead entra duas vezes); (c) teste com número real do Eduardo (não se sabe se algum bot manda WhatsApp). Acompanhar os primeiros leads reais na tabela de controle `EbiBgy55PbLmHgmh` e no Kommo. Ver [Manual de Infraestrutura §5](../manual-infraestrutura-kommo-drthiago.md).
- [ ] **Campanha Lead Ads (Meta, CA 03 `1798165994636924`)**: publicada em 23/11/2026, ver §Meta Ads abaixo. Falta conferir na tela: formulário selecionado nos 2 anúncios, mídias, Instagram e "Related media" em 0. Descartar à mão no Gerenciador o rascunho `52643109978782` (a API não exclui rascunho).
- [ ] (histórico) Lead Ads → Kommo: ver projeto em [Manual de Infraestrutura §5](../manual-infraestrutura-kommo-drthiago.md). Falta abrir os Salesbots Distribuição e Entrada Thiago e documentar o FUP com vídeos.
- [ ] **Segurança:** o nó `Enviar Schedule ao Meta` do fluxo de Agendados tem o **token de acesso do Meta escrito no JSON** do nó. Mover para uma credencial do n8n e **trocar o token** (ficou visível numa leitura do fluxo). Não gravar o valor aqui.
- [x] **RESOLVIDO 15/12/2026:** o token do Kommo estava válido; quem bloqueava era o domínio `*.kommo.com` (nginx 403 para o IP do n8n). Ver histórico de 15/12. Falta só decidir o reenvio do `Schedule` ao Meta dos 8 leads (foi pulado por falta de telefone).
- [ ] Confirmar com o Eduardo/equipe se 4 dias sem agendamento (27 a 30/11) é normal e qual período o dashboard usa.
- [ ] Webhook da Zale (`app.zaleagenteia.com`) na conta do Kommo: confirmar o que é (manual do Kommo §2.9).
- [ ] Apagar o [fluxo de leitura do Kommo](https://n8n.srv2164786.hstgr.cloud/workflow/2cqdDHyFGAZOu0lz) (uso único).

- [ ] **Atribuição reversa automática** (Meta por hora × hora do agendamento → colunas E–H de `Agendamentos 📅`): bloqueada por token Graph com `ads_read` da conta `1798165994636924` salvo como credencial do n8n (o token CAPI não deve ser reutilizado/copiado).
- [ ] Regravar na aba Conversas os 8 agendados de 10–14/12 sem linha (entraram por caminho fora do `unsorted.add`).

## 11. Histórico de mudanças
| Data | Mudança |
|---|---|
| 15/12/2026 | Criado o fluxo manual `Jk2HoRaVBrBHFWjh` para reenviar os 8 `Schedule` (leads 56146191, 57266535, 57025549, 57340835, 57270015, 57431259, 56247431, 55674175). Fase 1 (leitura + montagem) executada, execução `69204`: 8 de 8 com telefone, `event_time` = data original (dentro dos 7 dias). **Fase 2 executada com ordem do Eduardo (execução `69215`): `events_received: 8`.** Em `ads_get_dataset_stats`, os 8 ainda não apareciam 1 min depois (só 02/12 e 03/12): reconferir. Segue sem credencial do Meta no n8n (token escrito nos nós) |
| 15/12/2026 | **Schedule ao Meta sem eventos há ~12 dias: diagnóstico.** Dataset `1309021197390072` (CAPI) recebeu `Schedule` só em 02/12 e 03/12 (1 por dia, `ads_get_dataset_stats`). Desde 10/12 os 8 agendamentos (leads 56146191, 57266535, 57025549, 57340835, 57270015, 57431259, 56247431, 55674175) caíram em `META SCHEDULE PULADO: sem telefone nem e-mail` (histórico `8M8KvwbZrkxyxN8B`, ids 45 a 59), por causa do 403 do kommo.com (ver linha abaixo). Nenhum `META SCHEDULE FALHA`: o token do Meta não foi o problema. O nó `Enviar Schedule ao Meta` existe desde 26/11. Correção do domínio publicada hoje 12:56, **ainda não provada com agendamento novo**. Os 8 eventos **não foram reenviados** (anti-duplicata impede reprocessar pelo webhook; precisa de fluxo manual). Janela do Meta para `event_time`: 7 dias, o mais antigo (10/12 11:50) vence em 17/12 |
| 15/12/2026 | **Agendamentos sem telefone: corrigido.** Causa real: o domínio `contourculptclinique.kommo.com` devolve **403 do nginx** (sem cabeçalhos do Kommo) para o IP do servidor do n8n **quando a chamada leva token válido**; sem token ou com token inválido o mesmo domínio responde 401 JSON. O **mesmo token em `contourculptclinique.amocrm.com` responde 200**. Não era token revogado (conclusão de 13/12 estava errada). **Regra: toda chamada de API do n8n ao Kommo deste cliente usa `https://contourculptclinique.amocrm.com/api/v4/...`** (webhooks de entrada seguem no Kommo normal). Feito: (1) fluxo `iK9iVYgAMyxVUUyU`: `Buscar lead` e `Buscar contato` agora em amocrm.com + retry 3x (espera 3s), publicado; (2) fluxo `ZOpMsL7IrL8w1wKo` (Lead Ads): 4 nós trocados para amocrm.com, publicado; (3) backfill das linhas 17 a 24 da aba Agendamentos (leads 56146191, 57266535, 57025549, 57340835, 57270015, 57431259, 56247431, 55674175) lido em 2 chamadas em lote (`/leads?filter[id][]=...&with=contacts` e `/contacts?filter[id][]=...`, sem rajada). Fluxo de teste `9emawvt67JFO1RXL` ganhou testes D/E/F e a leitura em lote (reutilizável). **Ainda em kommo.com e inativos:** `OCbnlcyJc6oGymSC`, `lVzfXqNIybi52Tym`, `pnM5F9Mf4qIs6QFo`, `bd2gr1RluCpap1Dk` (trocar o domínio antes de usar). Tratar 403 em lote: preferir `filter[id][]` (até 60 ids por chamada) a 1 GET por lead |
| 13/12/2026 | **Agendamentos sem telefone (diagnóstico):** a planilha recebe só Data e entity_id desde 10/12 (último com telefone: 03/12). Causa: as duas chamadas à API do Kommo do fluxo de Agendados (`Buscar lead no Kommo` e `Buscar contato no Kommo`) voltam `403 Forbidden` em HTML do nginx (execução `58866`, lead `57431259`), o fluxo segue por `continueRegularOutput` e grava a linha vazia; o fallback pela aba Conversas também não acha (lead não veio de conversa). Teste no fluxo `9emawvt67JFO1RXL` (só GET `/api/v4/account`, 13/12 22:10 UTC): **sem token → 401 JSON do Kommo** (o servidor do n8n alcança o Kommo); **com o token da credencial `PmUQ0wuZMqEO5hMV` → 403 nginx**, com ou sem User-Agent de navegador. Conclusão: o Kommo recusa este token (revogado, integração desativada ou token bloqueado). O diagnóstico `OCbnlcyJc6oGymSC` também dá 403 em todos os GET. **Não corrigido: precisa de token novo, que só o Eduardo gera no Kommo.** Efeito colateral: eventos `Schedule` ao Meta desses leads foram pulados |
| 30/11/2026 | **Diagnóstico de agendamentos zerados:** fluxo de Agendados publicado e sem erro. Último payload 26/11 17:33 (lead 55959367). No Kommo, **nenhum lead entrou em AGENDADO depois disso** (único evento desde 26/11 17:30 é esse). O n8n não perdeu nada: não houve agendamento novo. Criado o fluxo de diagnóstico `OCbnlcyJc6oGymSC` |
| 25/11/2026 | Fluxo Lead Ads → Kommo: no caminho do **lead que já existia** (mandou mensagem antes dos 5 min), as respostas do formulário agora vão para o campo **Queixa / Área de Interesse** (`2613405`), igual ao lead novo, em vez de nota. Lê o lead antes: campo vazio = grava o bloco; com texto = acrescenta no fim; já com o `ID Lead Ads` = não duplica. Nota removida. Publicado por ordem do Eduardo. **Ainda não testado em lead real** e leads antigos (ex.: #56739479, Sara) seguem só com a nota |
| 23/11/2026 | Fluxo Lead Ads → Kommo: telefone normalizado (DDD + 8 dígitos) e checagem também na tabela `Conversas registradas`; corrige risco de duplicata por 9º dígito (a tabela tem números de 12 e 13 dígitos). Simulado offline e testado em execução manual (sem leads elegíveis) |
| 15/12/2026 | **Os 3 "Compras no site" da `MSG-PURCHASE` (Resultados, R$ 800 cada) são os Purchase de agendamento reenviados** (a coluna "Horas marcadas" não era a certa). Descobertos cruzando a atribuição por hora (`breakdowns: hourly_stats_aggregated_by_advertiser_time_zone`, `ads_get_ad_entities`, nível anúncio) com a hora de cada agendamento: AD02 às 15h = Amanda Ferreira Marini (11/12 15:45); AD03 às 21h = Celia (11/12 21:00); AD03 às 09h em 14/12 = Vilma Almeida (14/12 09:35). **Método reutilizável para saber quem o Meta atribuiu a qual anúncio** (o Meta não lista pessoas; Kommo e aba Conversas não têm campanha). Purchase de R$ 800 reenviado dos 8 (Meta `events_received=16`, 15/12 12:43). Atenção: ROAS e Compras da campanha agora contam agendamentos, não vendas |
| 15/12/2026 | Tentativa de campanha WhatsApp otimizando Schedule. **Não publica**: Schedule e Lead dão erro 2446814 ("Conversion event unavailable") ao publicar, em Leads e em Vendas. Só publicam Leads + CONVERSATIONS (sem pixel) ou Vendas + Purchase. Decisão do Eduardo: usar a campanha que já existe (`MSG-PURCHASE` `52646091593782`, otimiza Purchase) e **disparar Purchase tanto em agendamento quanto em procedimento**. Fluxo `iK9iVYgAMyxVUUyU` (agendados) agora envia também Purchase (valor R$ 800, `event_id` `purchase_agend_<lead>`, `origem_evento: agendamento`); o fluxo `PQAMxyyAqoiHr35w` (compras) já enviava Purchase com o valor real (`purchase_<lead>`). `MSG-SCHEDULE` `52646093425182` (Vendas) foi publicada e pausada de novo; o conjunto `52649526428382` e os anúncios `52649526438182`/`52649526440782` ficaram nela, ativos dentro de campanha pausada. Atenção: Purchase agora significa agendamento (R$ 800) ou venda; separar nos relatórios por `origem_evento`. Pendência: Eduardo girar o token do Meta e apagar o fluxo manual `Jk2HoRaVBrBHFWjh` |
| 23/11/2026 | Fluxo Lead Ads → Kommo **publicado** (ordem do Eduardo), `DATA_CORTE` ajustado para 23/11 10:36. Campanha Lead Ads `52643121054382` publicada na CA 03 com o formulário `DrThiago - Form 001` (`1887461179334504`). Rascunho duplicado `52643109978782` (público errado, com erro) marcado como DELETED pela API, mas ainda aparece como rascunho: descartar à mão |
| 20/11/2026 | Fluxo Lead Ads → Kommo construído (inativo) e testado com lead fictício `56589051`: criado em Leads de entrada, movido pelos robôs para Atendimento IA com tag `Heloisa`; o fluxo de Conversas descartou o aviso |
| 20/11/2026 | Estudo dos vídeos do Drive do Kommo (19 distintos nas 4 primeiras páginas, transcritos) e roteiros padronizados em [`roteiros-videos-medicos.md`](../roteiros-videos-medicos.md) |
| 20/11/2026 | Levantamento do Kommo (9 funis, campos, tags, automações vistas em print) e criação dos Manuais de Infraestrutura e Implementação. Criado o fluxo temporário [`2cqdDHyFGAZOu0lz`](https://n8n.srv2164786.hstgr.cloud/workflow/2cqdDHyFGAZOu0lz) (só leitura, inativo, apagar). Projeto Lead Ads → Kommo definido, **nada ligado** |
| 15/11/2026 | Cenário do Make analisado e recriado no n8n (Conversas), com anti-duplicata por telefone |
| 15/11/2026 | 31 telefones já existentes cadastrados no controle de Conversas |
| 15/11/2026 | Fila de 36 itens do Make migrada para o n8n (11 conversas gravadas) |
| 16/11/2026 | Frases da primeira mensagem passam a vir de data table (CONTÉM) |
| 16/11/2026 | Fluxo de Agendados criado; 23 leads da etapa recebidos |
| 16/11/2026 | Envio simultâneo sobrescreveu 22 linhas; corrigido com `Use Append` nos dois fluxos e linhas regravadas |
| 16/11/2026 | Nome e telefone dos agendados passam a vir da aba Conversas pelo entity_id |
| 16/11/2026 | Diagnóstico: Conversas parou em 15/11 18:27. Webhook de lead de entrada estava com URL inexistente (404) e a URL certa recebia só avisos de mudança de etapa (descartados) |
| 16/11/2026 | Diagnóstico "nenhum lead na planilha": webhook já chegava com `unsorted.add`, mas o anúncio passou a usar outra mensagem ("Olá! Posso ter mais informações sobre isso?" / "...sobre a consulta?") e o filtro descartava. Frases adicionadas na tabela. Descartados antes disso (ex.: lead 56445977 Mariana Lopes, 14:15; 56455433 Gil, 16:18) não foram regravados |
| 16/11/2026 | 17 leads perdidos reenviados pelo próprio fluxo de Conversas (só data, ID e mensagem padrão; sem nome/telefone). No controle anti-duplicata entram com chave `lead_<id>` |
| 15/12/2026 | Fluxo de Conversas `qPWy230Z8Cw5N8Uj` sem filtro de frases: toda conversa nova entra (1 linha por telefone). Tabela de frases ficou sem uso |
| 18/12/2026 | **A mudança de 15/12 (sem filtro de frases) estava só no rascunho: nunca foi publicada.** A versão ativa de `qPWy230Z8Cw5N8Uj` seguia a de 16/11 (com filtro), então toda mensagem inicial fora das 3 frases era descartada. Publicada a versão `25beb57c` ("Aceita toda mensagem inicial") em 18/12. Conversas novas que chegaram com outra mensagem entre 15/12 e a publicação **não entraram na planilha** (não regravadas ainda). **Lição:** depois de `update_workflow`, conferir `activeVersionId == versionId` em `get_workflow_details` (`sameAsDraft: false` = rascunho não publicado) |
| 18/12/2026 | Regravação das conversas descartadas desde 15/12: **bloqueada**. A API do Kommo (`contourculptclinique.kommo.com`) respondeu `403 Forbidden` (página nginx) ao n8n em 13:22, 13:41 e 14:24 UTC, até no fluxo antigo `sIXaaPGM84vxjrSo`. Causa não confirmada (suspeita: bloqueio por IP/limite). Fluxo de leitura pronto e inativo: `RFdd5gcvWrXGGn7y` (leads criados desde 15/12 00:00 BRT, epoch 1797303600). Falta: cruzar por `entity_id` com a aba, buscar nome/telefone e gravar com "(inicial não capturada)". Apagar o fluxo ao terminar |
| 15/12/2026 | Dash `metrics-odr/dash-dr-thiago-virgili` (https://metrics-odr.github.io/dash-dr-thiago-virgili/, build a cada ~30 min, lê a planilha por CSV, ver `CLAUDE.md` do repo): o "Tráfego Pago" (`o=1`) vinha só da mensagem padrão. Commit `aec9bbc` passa a ler, na aba `Agendamentos 📅`, colunas opcionais **Origem** ("Tráfego Pago"), **Campanha (Meta)**, **Conjunto (Meta)**, **Anúncio (Meta)**; com Origem preenchida o agendamento conta como tráfego pago e a página Agendamentos mostra campanha · anúncio. **Colunas ainda não criadas na planilha e fluxo de atribuição ainda não construído** (falta token Graph com `ads_read`; ver pendências) |
| 15/12/2026 | Planilha ajustada (fonte da dash): (1) `Conversas Iniciadas 💬` linhas 643–650 = 8 agendados de 10–14/12 que não tinham conversa (Data = criação do lead, mensagem "(inicial não capturada)", Agendado=SIM pela fórmula; coluna I não é escrita à mão, é ARRAYFORMULA); (2) `Agendamentos 📅` ganhou E–H (Origem, Campanha (Meta), Conjunto (Meta), Anúncio (Meta)) e as 3 atribuídas à `MSG-PURCHASE` (Amanda 11/12 AD02, Celia 11/12 AD03, Vilma 14/12 AD03) estão preenchidas. Dash republicada (Actions 17:04Z) e confirmada: as 3 saem como Tráfego Pago com campanha/anúncio. Atribuição feita à mão com a ferramenta Meta Ads (insights por hora); automação no n8n segue pendente (token CAPI não tem `ads_read`) |
| 15/12/2026 | Sem token Graph com `ads_read` (não dá para gerar), a atribuição automática virou **tarefa agendada** `trig_01ESRt8QzaEFfM2yYq9xJHWm` ("Dr Thiago \| Atribuição dos agendados ao tráfego pago", todo dia 12:43 e 20:43 BRT, sessão nova): refaz o cruzamento Meta por hora × hora do agendamento com a ferramenta Meta Ads, grava Origem/Campanha/Conjunto/Anúncio em `Agendamentos 📅` E–H só com correspondência única, e regrava conversas faltantes. **Precisa de conectores Meta Ads e Google Sheets adicionados na rotina** (https://claude.ai/code/routines/trig_01ESRt8QzaEFfM2yYq9xJHWm); a criação por aqui não aceita conectores |
