# MedNexus (Clã da Medicina)

> Guia de Meta Ads da conta: [`../mednexus.md`](../mednexus.md). **Nunca** gravar valores de tokens ou senhas.

Atualizado em 03/12/2026.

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
| Regras | Lead que não mandou mensagem em 3 min recebe o template de recuperação |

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
| [New Subscriptions 🛒](https://docs.google.com/spreadsheets/d/1npTWHf_taXBhGlOT-WFtlt7CvX44sVbKf8WGs8nQhgE/edit#gid=510373601) | Data, Nome, Email, Telefone, Produto, Oferta, Faturamento, Receita, Método (A a I); `utm_cap-source`, Campanha, Conjunto, Anúncio (J a M, **fórmulas**, não gravar); UF, Cidade, Zip Code (N a P) | **Cliente novo** (1 linha por comprador). Gravada pelo cenário do Make (hoje) ou pelo fluxo do n8n (pronto, ainda desligado da Greenn). Ver seção 8 |
| [All Payments 🛒](https://docs.google.com/spreadsheets/d/1npTWHf_taXBhGlOT-WFtlt7CvX44sVbKf8WGs8nQhgE/edit#gid=421742527) | mesmas colunas | **Todo pagamento** pago da Greenn (inclui recorrência e comprador antigo) |
| Leads 👥 (gid 179764332) | coluna `MQL` (DSQ/QLF) | Outra regra, do formulário; **não** é a marcação das conversas |

## 5. Ativos no n8n
### Fluxos
| Nome | ID | Status |
|---|---|---|
| [Flow \| MedNexus \| Lead Ads \| Sheets > Umbler - Envia template para lead que não iniciou conversa](https://n8n.srv2164786.hstgr.cloud/workflow/pKztD0C0GcKtXdWW) | `pKztD0C0GcKtXdWW` | Publicado em 25/11/2026 |
| [Flow \| MedNexus \| Geral \| Umbler > Sheets - Classifica se o lead é médico nas conversas](https://n8n.srv2164786.hstgr.cloud/workflow/o2H9aQJKauSqrcJk) | `o2H9aQJKauSqrcJk` | Publicado em 01/12/2026 (10h, 15h e 21h, Brasília) |
| [Flow \| MedNexus \| Geral \| Umbler > Sheets - Registra conversa iniciada](https://n8n.srv2164786.hstgr.cloud/workflow/7oUC0QOdKQUzALGB) | `7oUC0QOdKQUzALGB` | Publicado (webhook NewChat) |
| [Flow \| MedNexus \| Geral \| Greenn > Sheets - Registra nova assinatura na aba New Subscriptions](https://n8n.srv2164786.hstgr.cloud/workflow/MKQxr9JxAgs9R1oD) | `MKQxr9JxAgs9R1oD` | Publicado, mas **sem receber vendas**: a Greenn ainda aponta para o Make (última execução 30/11/2026, teste) |
| Fluxos manuais `... Manual > Umbler - ... (teste)` (inclui `rxVifXzjUOIEWlwh`, lê mensagens de um chat) | vários | Só leitura, apagar depois |

### Data tables
| Nome | ID | Colunas | Para quê |
|---|---|---|---|
| Table \| MedNexus \| Lead Ads \| Leads conferidos na Umbler (anti-duplicata) | `VEPTHg2QPq4ZmDXd` | lead_ads_id, telefone, resultado (`template_enviado`, `erro_envio`, `iniciou_conversa`, `sem_telefone_valido`), umbler_http, umbler_mensagem_id, erro, lead_criado_em, registrado_em | 1 conferência/envio por lead e log do resultado |

### Credenciais
| Nome | Status |
|---|---|
| `Cred | MedNexus | Umbler` (`8WDy2VzzHe2L6Jre`) | Token do usuário Adriano Freitas |
| `Cred | ESM | Google Service Account account` (`6deuhYvp4Sfr43Qc`) | Leitura da planilha |

## 6. Regras do fluxo de recuperação
- Roda a cada minuto; considera só leads criados depois de 25/11/2026 12:05 (BRT), com 3 a 60 min de idade.
- "Iniciou conversa" = o lead mandou mensagem no canal oficial a partir de 15 min antes do formulário (`lastActiveUTC` do contato na Umbler). Não usa a aba Conversas.
- Não iniciou: envia o template e grava o resultado na tabela. Não escreve na planilha.

## 7. Classificação "É médico?" nas conversas (01/12/2026)
- Fluxo `o2H9aQJKauSqrcJk`, 3x ao dia. Lê a aba Conversas, pega linhas com E vazio de hoje e ontem e linhas `Aguardando` dos últimos 7 dias, busca a conversa na Umbler pelo telefone e grava só a coluna E. Nunca altera SIM, NÃO ou Finalizado.
- Regras (por palavras-chave, **sem IA**: não há credencial de IA no n8n): NÃO = disse que não é médico ou citou outra profissão (psicólogo, dentista, nutricionista, estudante etc.); SIM = citou especialidade, CRM ou se disse médico, ou o nome tem Dr/Dra/Doutor (só se a conversa não contradiz); plano B = resposta "Você é médico?" que vem colada na 1ª mensagem do lead de formulário; Finalizado = fluxo do bot terminou, a última mensagem foi do bot e passaram 3h sem resposta; Aguardando = demais casos.
- API da Umbler: mensagens vêm de `GET /chats/{id}/relative-messages/` com `Take`, `EventAtUTC` (agora) e `Direction=1`. Sem esses parâmetros volta lista vazia. `source`: `Contact` = lead, `Bot` = fluxo, `External` = equipe.
- Marcação mais fina que a lista de palavras (ex.: "harmonização íntima") fica em Aguardando; dá para trocar por IA quando houver credencial.

## 8. Vendas da Greenn > aba New Subscriptions (investigado em 03/12/2026)
**Regra de negócio:** `New Subscriptions` = cliente novo, uma linha por comprador. Quem já comprou **não** pode entrar de novo; o pagamento dele vai só para `All Payments`.

| Item | Valor |
|---|---|
| Webhook da Greenn hoje | Cenário do **Make** `Assinatura Green > Google Sheets` (id `4800251`, ativo, team My Team `647864`, dono Thiago Costa), data store `MedNexus` (id `88115`) |
| Chave de duplicidade do Make | `client.id` **da Greenn** (data store). **Não compara e-mail nem telefone** |
| Chave de duplicidade do n8n | telefone (DDD + 8 últimos dígitos) **ou** e-mail, lendo a própria aba New Subscriptions |
| Webhook do n8n (pronto) | `https://n8n.srv2164786.hstgr.cloud/webhook/mednexus-geral-greenn-sheets-novas-assinaturas-359b1dfaf25d` |
| Passo pendente | Trocar a URL do webhook na Greenn para a do n8n **e** desligar o cenário do Make no mesmo momento (só o Eduardo/quem tem a Greenn) |

**Caso Thiago Virgili (03/12/2026):** já estava em New Subscriptions desde 27/08/2026 (2 linhas, mesmo e-mail `thiagovirgili@hotmail.com` e telefone `5518997780775`). Em 03/12 (16:48 UTC) a Greenn mandou nova cobrança do `MedNexus Pro` (R$ 3.000,00, receita R$ 2.879,30). O Make não achou o `client.id` no data store e gravou **linha 116** em New Subscriptions (e a linha correspondente em All Payments, que está correta). O n8n não participou (sem execução em 03/12). Com o fluxo do n8n no ar, essa linha teria sido barrada.
- **Ação pendente:** limpar A116:I116 da aba New Subscriptions (a tentativa foi bloqueada pelo Google Sheets em 03/12). Valores originais: `03/12/2026 | Thiago Virgili | thiagovirgili@hotmail.com | 5518997780775 | MedNexus Pro | MedNexus Pro | R$ 3.000,00 | R$ 2.879,30 | CREDIT_CARD`. Não tocar nas colunas J a M (fórmulas).
- Antes de limpar qualquer linha de New Subscriptions, conferir se o e-mail/telefone já existe acima.

## 9. Legado
- Existe uma **automação antiga externa** (não está no n8n nem no Make do Eduardo; provável Apps Script na planilha) que envia o mesmo template ~3 min após o lead e preenche `Iniciou Recuperação` / `Erro Umbler`. Usa o usuário Adriano na API. Confirmado no chat do lead da linha 415 em 25/11/2026.
- Por ordem do Eduardo (25/11/2026), as duas rodam em paralelo: o lead pode receber o template duas vezes.

## 10. Pendências
- [ ] Decidir se a automação antiga será desligada; localizar onde ela está.
- [ ] Coluna `Iniciou Conversa?` marca SIM em lead que só respondeu depois do template (linha 415): revisar a regra da automação antiga.
- [ ] Mapear demais funis.
- [ ] Limpar a linha 116 de New Subscriptions (Thiago Virgili, duplicata de cliente). Ver seção 8.
- [ ] Migrar a Greenn do Make para o n8n (trocar webhook + desligar o cenário do Make), para a regra de e-mail/telefone valer.
- [ ] Apagar os fluxos manuais de teste da pasta MedNexus.
- [ ] Avaliar IA no lugar das palavras-chave na classificação `É médico?` (precisa de credencial de IA no n8n).

## 11. Histórico de mudanças
| Data | Mudança |
|---|---|
| 03/12/2026 | Documentadas as abas New Subscriptions e All Payments, o fluxo da Greenn e a causa da duplicata do Virgili (Make deduplica por client.id) |
| 01/12/2026 | Criado e publicado o fluxo que marca `É médico?` nas conversas 3x ao dia (Umbler > Sheets) |
| 25/11/2026 | Criado o fluxo de recuperação de Lead Ads via Umbler e a tabela de controle; publicado |
