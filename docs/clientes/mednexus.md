# MedNexus (Clã da Medicina)

> Guia de Meta Ads da conta: [`../mednexus.md`](../mednexus.md). **Nunca** gravar valores de tokens ou senhas.

Atualizado em 17/12/2026.

## 1. Resumo
| Item | Valor |
|---|---|
| Campo `Cliente` no padrão | `MedNexus` |
| Status | ativo |
| Funis | `Lead Ads` (formulário nativo → WhatsApp). Demais a mapear |
| Pasta no n8n | `MedNexus` (`hR1cAjU9b5L0fJ9l`) |

## 2. Funis
### 2.1 Lead Ads
| Item | Valor |
|---|---|
| Origem do lead | Formulário nativo do Meta (`Form MedNexus-copy`) → aba Lead Form Nativo 👥 → WhatsApp Oficial (Umbler) |
| Campanhas Meta | `MEDNEXUS | ... | LEAD-ADS | ...` |
| Fluxos n8n | `Flow | MedNexus | Lead Ads | Sheets > Umbler - Envia template para lead que não iniciou conversa` |
| Regras | Lead que não mandou mensagem em 10 min recebe o template de recuperação |

## 3. Contas e sistemas
### 3.1 Meta Ads
Conta Clã da Medicina (`900675294624191`). Detalhes em [`../mednexus.md`](../mednexus.md).

### 3.2 WhatsApp (Umbler uTalk)
| Item | Valor |
|---|---|
| Organização | `mednexus` (`ajMlvCQ8P2Hg3g4U`) |
| API | `https://app-utalk.umbler.com/api/v1/` · [documentação](https://app-utalk.umbler.com/api/docs/index.html) |
| Usuário do token | Adriano Freitas (`ajMlvCQ8P2Hg3g4S`) |
| Canal oficial em uso | Adriano API Oficial, +55 31 99573-7575 (`anS6OpBMF_oRA1d6`) |
| Outros canais | Equipe Mednexus API (+55 31 97241-9943, aguardando ir ao ar), Suporte Marina (broker), canais broker desativados |
| Bot de atendimento | Fluxo atendimento versão 2 (`amtTEItDWzqY2xax`), gatilhos manuais "Recuperação" e "Recuperação com resposta" |
| Template de recuperação | Recuperação MQL especialidade v2 - novo (`av7_a08f7k3tFLSv`), MARKETING, sem variáveis |

Endpoints usados: `GET /contacts/phone/` (contato pelo telefone, com `channels[].lastActiveUTC` = última mensagem do lead), `GET /contacts/{id}/chats/`, `GET /chats/{id}/relative-messages/`, `POST /template-messages/simplified/` (`fromPhone`, `toPhone`, `templateId`, `params`, `organizationId`).

## 4. Planilhas
| Planilha | Link / ID | Compartilhada com a conta de serviço? |
|---|---|---|
| MEDNEXUS \| Planilha Central | [abrir](https://docs.google.com/spreadsheets/d/1npTWHf_taXBhGlOT-WFtlt7CvX44sVbKf8WGs8nQhgE/edit) | Sim (leitura confirmada em 25/11/2026) |

| Aba | Colunas relevantes | Quem preenche |
|---|---|---|
| [Lead Form Nativo 👥](https://docs.google.com/spreadsheets/d/1npTWHf_taXBhGlOT-WFtlt7CvX44sVbKf8WGs8nQhgE/edit#gid=1586709478) | `id` (`l:...`), `created_time` (ISO com fuso, ex. `2026-11-25T07:18:04-05:00`), `phone_number` (`p:+55...`), `Iniciou Conversa?`, `Iniciou Recuperação`, `Erro Umbler` | Webhook do Lead Ads (pode falhar) + automação antiga (colunas de recuperação) |
| [Conversas 💬](https://docs.google.com/spreadsheets/d/1npTWHf_taXBhGlOT-WFtlt7CvX44sVbKf8WGs8nQhgE/edit#gid=718101807) | Data, Mensagem, Nome, Telefone, `É médico?` (coluna E, lista: SIM, NÃO, Aguardando, Finalizado), Campanha, Conjunto, Anúncio | Webhook da Umbler (A a D, fluxo `7oUC0QOdKQUzALGB`) + fluxo de classificação (só coluna E) |
| Leads 👥 (gid 179764332) | coluna `MQL` (DSQ/QLF) | Outra regra, do formulário; **não** é a marcação das conversas |

## 5. Ativos no n8n
### Fluxos
| Nome | ID | Status |
|---|---|---|
| [Flow \| MedNexus \| Lead Ads \| Sheets > Umbler - Envia template para lead que não iniciou conversa](https://n8n.srv2164786.hstgr.cloud/workflow/pKztD0C0GcKtXdWW) | `pKztD0C0GcKtXdWW` | Publicado em 25/11/2026 |
| [Flow \| MedNexus \| Geral \| Umbler > Sheets - Classifica se o lead é médico nas conversas](https://n8n.srv2164786.hstgr.cloud/workflow/o2H9aQJKauSqrcJk) | `o2H9aQJKauSqrcJk` | Publicado em 01/12/2026 (10h, 15h e 21h, Brasília) |
| [Flow \| MedNexus \| Geral \| Umbler > Sheets - Registra conversa iniciada](https://n8n.srv2164786.hstgr.cloud/workflow/7oUC0QOdKQUzALGB) | `7oUC0QOdKQUzALGB` | Publicado (webhook NewChat) |
| [Flow \| MedNexus \| Geral \| Agendado > Meta Ads - Pausa em R$ 300 de gasto com imposto e reativa à 0h](https://n8n.srv2164786.hstgr.cloud/workflow/t3qTIPUVzNypLQiF) | `t3qTIPUVzNypLQiF` | **PUBLICADO** (versão `12f54dc9`, 16/12/2026). 2 gatilhos: a cada 5 min (pausa, limite **R$ 300 com imposto**, fator 1,13806) e todo dia às 0h America/Sao_Paulo (reativa). Credencial `Cred \| MedNexus \| Meta Ads API - BM Mednexus` (`wGIFBxXLq87nFuJD`). Ver seção 12 |
| Fluxos manuais `... Manual > Umbler - ... (teste)` (inclui `rxVifXzjUOIEWlwh`, lê mensagens de um chat) | vários | Só leitura, apagar depois |

### Data tables
| Nome | ID | Colunas | Para quê |
|---|---|---|---|
| Table \| MedNexus \| Lead Ads \| Leads conferidos na Umbler (anti-duplicata) | `VEPTHg2QPq4ZmDXd` | lead_ads_id, telefone, resultado (`template_enviado`, `erro_envio`, `iniciou_conversa`, `sem_telefone_valido`), umbler_http, umbler_mensagem_id, erro, lead_criado_em, registrado_em | 1 conferência/envio por lead e log do resultado |

| Table \| MedNexus \| Geral \| Pausas pelo limite diário de gasto (histórico) | `MfpisII42eXvTWGq` | registrado_em, conta_id, campanha_id, campanha_nome, gasto_dia_total (com imposto), limite, resultado (`pausada`, `erro_pausa`, `reativada`, `erro_reativacao`, `reativacao_ignorada`), erro | 1 linha por pausa e por reativação. A **última linha** de cada campanha decide se a reativação das 0h age (`pausada` ou `erro_reativacao`). Não apagar linhas |

### Credenciais
| Nome | Status |
|---|---|
| `Cred | MedNexus | Umbler` (`8WDy2VzzHe2L6Jre`) | Token do usuário Adriano Freitas |
| `Cred | ESM | Google Service Account account` (`6deuhYvp4Sfr43Qc`) | Leitura da planilha |

## 6. Regras do fluxo de recuperação
- Roda a cada minuto; considera só leads criados depois de 25/11/2026 12:05 (BRT), com 10 a 60 min de idade (espera subiu de 3 para 10 min em 09/12/2026, por causa do atraso da Umbler).
- "Iniciou conversa" = o lead mandou mensagem no canal oficial a partir de 15 min antes do formulário (`lastActiveUTC` do contato na Umbler). Não usa a aba Conversas.
- Não iniciou: envia o template e grava o resultado na tabela.
- Desde 10/12/2026, depois do envio com sucesso o fluxo lê a aba Conversas e, se não houver linha `[Recuperação]` com o telefone (hoje ou ontem), acrescenta uma (A Data, B mensagem do template, C vazio, D telefone só com dígitos). Motivo: a Umbler **não** dispara o webhook NewChat para conversa aberta só pelo template; as linhas `[Recuperação]` que apareciam na planilha vinham da automação antiga (só quando ela marcava `Iniciou Recuperação`). Lead que só o n8n atendeu ficava sem linha (caso +55 14 99837-9753, 09/12).

## 7. Classificação "É médico?" nas conversas (01/12/2026)
- Fluxo `o2H9aQJKauSqrcJk`, 3x ao dia. Lê a aba Conversas, pega linhas com E vazio de hoje e ontem e linhas `Aguardando` dos últimos 7 dias, busca a conversa na Umbler pelo telefone e grava só a coluna E. Nunca altera SIM, NÃO ou Finalizado.
- Regras (por palavras-chave, **sem IA**: não há credencial de IA no n8n): NÃO = disse que não é médico ou citou outra profissão (psicólogo, dentista, nutricionista, estudante etc.); SIM = citou especialidade, CRM ou se disse médico, ou o nome tem Dr/Dra/Doutor (só se a conversa não contradiz); plano B = resposta "Você é médico?" que vem colada na 1ª mensagem do lead de formulário; Finalizado = fluxo do bot terminou, a última mensagem foi do bot e passaram 3h sem resposta; Aguardando = demais casos.
- API da Umbler: mensagens vêm de `GET /chats/{id}/relative-messages/` com `Take`, `EventAtUTC` (agora) e `Direction=1`. Sem esses parâmetros volta lista vazia. `source`: `Contact` = lead, `Bot` = fluxo, `External` = equipe.
- Marcação mais fina que a lista de palavras (ex.: "harmonização íntima") fica em Aguardando; dá para trocar por IA quando houver credencial.

## 8. Falha conhecida: lead que mandou mensagem recebe o template (diagnóstico de 09/12/2026)
Caso: lead `l:1502402101776215` (+55 41 98481-8175), formulário 11:10:33 (BRT).
| Hora (BRT) | Evento (lido na Umbler, chat `relative-messages`) |
|---|---|
| 11:10:47 | Lead mandou a mensagem do anúncio (`ad: true`, "Preenchi seu formulário...") |
| 11:13:42 | Automação antiga (usuário Adriano) enviou o template e **criou o contato** na Umbler |
| 11:14:02 | Fluxo n8n `pKztD0C0GcKtXdWW` consultou o contato: `lastActiveUTC = null` → "não iniciou" → enviou o 2º template |
| 11:15:38 | **Só agora** a Umbler gravou a mensagem do lead (`createdAtUTC`), ~5 min depois de ela ter sido enviada |
- Causa: a mensagem de Click-to-WhatsApp chega na Umbler com atraso (aqui ~5 min; o campo `eventAtUTC` mostra a hora real, `createdAtUTC` a hora em que a Umbler recebeu). A checagem de 3 min lê `lastActiveUTC`, que ainda estava vazio. A automação antiga nem confere. Resultado: 2 templates para quem já tinha escrito.
- Correção aplicada em 09/12/2026: espera da checagem de 3 para 10 min (`ESPERA_MIN` no nó `Selecionar leads prontos`). A automação antiga continua ligada e segue mandando o 2º template.

## 9. Legado
- Existe uma **automação antiga externa** (não está no n8n nem no Make do Eduardo; provável Apps Script na planilha) que envia o mesmo template ~3 min após o lead e preenche `Iniciou Recuperação` / `Erro Umbler`. Usa o usuário Adriano na API. Confirmado no chat do lead da linha 415 em 25/11/2026.
- Por ordem do Eduardo (25/11/2026), as duas rodam em paralelo: o lead pode receber o template duas vezes.

## 10. Pendências
- [ ] Desligar a automação antiga (ela manda o template em 3 min sem conferir e causa o 2º template).
- [ ] Decidir se a automação antiga será desligada; localizar onde ela está.
- [ ] Coluna `Iniciou Conversa?` marca SIM em lead que só respondeu depois do template (linha 415): revisar a regra da automação antiga.
- [ ] Mapear demais funis.
- [ ] Apagar os fluxos manuais de teste da pasta MedNexus.
- [ ] Avaliar IA no lugar das palavras-chave na classificação `É médico?` (precisa de credencial de IA no n8n).

## 11. Histórico de mudanças
| Data | Mudança |
|---|---|
| 17/12/2026 | Fluxo `t3qTIPUVzNypLQiF`: corrigida a **re-pausa logo após a reativação das 0h** (seção 12.1). Gasto do dia passou de `date_preset=today` para `time_range` com a data de hoje (Brasília) e a soma ignora linha de outro dia. Publicado (versão `47d64300`); teste manual exec. 76233 ok |
| 16/12/2026 | Diagnosticada a aba Conversas com mensagens que não são de lead novo (seção 13); nada alterado no fluxo `7oUC0QOdKQUzALGB`, correção aguarda decisão |
| 16/12/2026 | Fluxo `t3qTIPUVzNypLQiF`: limite de R$ 600 (gasto sem imposto) trocado por **R$ 300 com imposto** (gasto da API x 1,13806) e criada a **reativação às 0h** (campanhas que o próprio fluxo pausou). Testado: leitura com imposto (exec. 71289) e reativação ponta a ponta (exec. 71292, campanha reativada e relida no Meta). Seis pausas de 11/12 fechadas no histórico como `reativada` para não serem reativadas por engano (seção 12) |
| 11/12/2026 | Criado (despublicado) o fluxo `t3qTIPUVzNypLQiF` que pausa as campanhas das 2 contas ao somar R$ 600 de gasto no dia, e a tabela `MfpisII42eXvTWGq`; credencial ligada, leitura e pausa testadas (exec. 55971 e 55978), 6 campanhas reativadas após o teste e fluxo publicado em 11/12/2026 (seção 12) |
| 10/12/2026 | Fluxo de recuperação passou a gravar a linha `[Recuperação]` na aba Conversas (com checagem de duplicata); linha do +55 14 99837-9753 lançada à mão |
| 09/12/2026 | Espera do fluxo de recuperação de 3 para 10 min (publicado) |
| 09/12/2026 | Diagnosticado o template enviado a lead que já tinha escrito (atraso da Umbler); fluxo manual `rxVifXzjUOIEWlwh` apontado para o telefone do caso (só leitura) |
| 01/12/2026 | Criado e publicado o fluxo que marca `É médico?` nas conversas 3x ao dia (Umbler > Sheets) |
| 25/11/2026 | Criado o fluxo de recuperação de Lead Ads via Umbler e a tabela de controle; publicado |

## 12. Limite diário de R$ 300 com imposto e reativação às 0h (atualizado em 16/12/2026)
- Pedido do Eduardo: o fluxo de R$ 600 não pausou nada com limite de 300. Causas: (1) o limite publicado ainda era **R$ 600**; (2) o gasto vinha da API do Meta **sem imposto**; (3) o fluxo só pausava, não reativava no dia seguinte. Regra nova: somar o gasto do dia das **CA1 `900675294624191` + CA2 `621590540931248`**, multiplicar pelo fator de imposto e, se chegar a **R$ 300**, pausar campanha por campanha. À 0h, reativar o que o fluxo pausou para o novo dia começar já gastando.
- **Fator de imposto:** `tax_factor = 1,13806`, lido em 16/12/2026 da dashboard do MedNexus (<https://metrics-odr.github.io/dash-mednexus/>, JSON em `<script id="payload">`, `build.tax_factor`). Mesmo valor da Larissa. Está no nó `Definir contas e limite` (`FATOR_IMPOSTO`); se a dashboard mudar o fator, trocar lá. Limite no mesmo nó (`LIMITE_DIA_BRL`).
- **Pausa (a cada 5 min):** lê `act_<id>/insights` (`date_preset=today`, `level=account`, fuso America/Sao_Paulo) das 2 contas, soma, multiplica pelo fator. Se `>= 300`: lista as campanhas `ACTIVE` e faz `POST /<campanha_id>` com `status=PAUSED`; grava em `gasto_dia_total` o total **com imposto**. Conjuntos e anúncios não são tocados; campanha que já estava pausada não é tocada.
- **Reativação (0h, `America/Sao_Paulo`, timezone do workflow):** lê a tabela de histórico; para cada campanha cuja **última linha** é `pausada` ou `erro_reativacao` nos últimos 3 dias, consulta o status atual no Meta. Se `PAUSED`: `POST status=ACTIVE` e grava `reativada` (ou `erro_reativacao`, que tenta de novo na noite seguinte). Se já não está `PAUSED` (alguém mexeu): não toca e grava `reativacao_ignorada`. **Campanha pausada por outro motivo nunca entra no histórico e nunca é reativada.**
- ~~À 0h o `today` do Meta zera~~ **Errado** (ver 12.1): o `today` ainda devolveu o dia anterior às 00:03. Hoje o fluxo usa a data explícita e ignora linha de outro dia.
- Fechamento do histórico de 11/12: as 6 pausas do teste de 11/12 (reativadas à mão na época) ganharam linha `reativada` em 16/12 para a reativação não agir sobre elas.
- **Testes de 16/12/2026:** exec. 71289 (leitura com imposto, limite 1: gasto do dia ainda R$ 0, não pausou); exec. 71292 (reativação ponta a ponta: pausei à mão a campanha `120257007156670242` da CA2, registrei como `pausada`, o fluxo escolheu só ela, confirmou `PAUSED`, reativou e gravou `reativada`; leitura posterior no Meta: `ACTIVE`). A parte de **pausa** com gasto real acima do limite não foi repetida hoje (já testada em 11/12, nós inalterados).
- Fonte do gasto: **API do Meta, não a planilha**. O total usa o gasto **da conta** (campanhas já pausadas também gastaram).
- Limites conhecidos: (1) o Meta atrasa o relatório alguns minutos, então o gasto passa de R$ 300 antes da pausa; (2) campanha reativada à mão no mesmo dia depois do limite é pausada de novo na rodada seguinte; (3) se o fluxo ficar fora do ar à 0h, a reativação só acontece na noite seguinte (a janela de 3 dias cobre isso); (4) o fator de imposto é fixo no nó.
- Pendência: nenhuma da parte do Eduardo (credencial ligada em 11/12/2026).

### 12.1 Falha de 17/12/2026: reativou às 0h e pausou de novo às 00:03
- Sintoma (Eduardo): campanhas pausadas pelo limite na noite de 16/12 não estavam ligadas de manhã; ele teve de ligar à mão.
- O que aconteceu (execuções lidas): pausa às 21:13 de 16/12 (R$ 304,39 com imposto, 3 campanhas da CA2). **00:00:01 de 17/12 (exec. 74881): a reativação funcionou**, as 3 campanhas voltaram (`success: true`, linhas `reativada`). **00:03:20 (exec. 74889): o fluxo pausou as 3 de novo**, porque a CA2 ainda devolveu `date_start: 2026-12-16` com R$ 269 (R$ 306,14 com imposto) no `date_preset=today`. Às 00:08 já voltou vazio (dia novo). A última linha do histórico ficou `pausada` e nada reativa de novo até a 0h seguinte.
- Causa: o `today` do Meta demora alguns minutos para virar o dia e devolve o dia anterior logo após a 0h. A seção 12 dizia que "a rodada das 0h05 já enxerga gasto 0": **era suposição, não estava testada**.
- Correção (17/12/2026): nó `Buscar gasto do dia na conta` usa `time_range` com `since=until=hoje` (America/Sao_Paulo) no lugar de `date_preset`; nó `Somar gasto das duas contas` só conta linha com `date_start` igual a hoje (outra data entra como R$ 0 e aparece no detalhe como "ignorado"). Teste manual exec. 76233: `date_start: 2026-12-17`, total R$ 0,92, sem pausa.
- **Não testado ainda com virada de dia real**: a prova é a próxima 0h (18/12). Conferir às 0h05 que as campanhas pausadas na véspera seguem ativas e que o histórico tem `reativada` sem nova `pausada`.
- Estado em 17/12 de manhã: as 3 campanhas CA2 foram ligadas à mão pelo Eduardo. A última linha delas no histórico é `pausada` (00:03). Se ficarem ativas, a 0h de 18/12 grava `reativacao_ignorada` e não toca.

## 13. Aba Conversas com mensagens que não são de lead novo (diagnóstico de 16/12/2026)
- Sintoma: linhas de 16/12 (1335 em diante) com "Boa tarde! Gostaria de continuar o atendimento?", "Por falta de retorno, vou finalizar o atendimento.", "Qual a sua área de atuação?", "Segue link da reunião", etc., todas com campanha `não encontrado`.
- Causa (lida nas execuções 73149 e 73169 do fluxo `7oUC0QOdKQUzALGB`): o webhook da Umbler manda o evento `NewChat` para **todo chat novo**, inclusive os abertos pela própria equipe ou pelo bot para contato antigo. Nesses payloads `LastMessage.Source` é `External` (equipe) ou `Bot`, o contato tem `LastActiveUTC` de meses atrás (ex.: 2026-07) e a mensagem é enviada, não recebida. O fluxo grava tudo sem filtro (só tem anti-duplicata zero, como descrito na regra do fluxo).
- Não é falha de execução: todas as execuções do dia estão `success`. É a ausência de filtro.
- Correção proposta (não aplicada): gravar só quando `LastMessage.Source = "Contact"` (lead escreveu primeiro), ou quando o evento vier de lead de formulário/anúncio (mensagem com `Ad` preenchido ou texto `[Recuperação]`). Validar antes contra o histórico de webhooks (`CUJMISycDPGrbBCa`, coluna `payload`) para não perder linhas legítimas.
- Efeito colateral a considerar: a classificação `É médico?` (fluxo `o2H9aQJKauSqrcJk`) também processa essas linhas e as marca como Aguardando/Finalizado.
