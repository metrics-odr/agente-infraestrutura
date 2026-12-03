# Eduardo ESM (operação própria)

> **Nunca** gravar valores de tokens ou senhas: só o nome e o local da credencial.
> Arquivo criado em 01/12/2026, **depois** de os ativos já existirem (o `padrao-n8n.md` pede criar antes). Em 02/12/2026 os ativos foram renomeados para o padrão (`EduardoESM`, funil `Diagnóstico Médico`) e organizados na pasta do cliente.

Atualizado em 03/12/2026.

## 1. Resumo
| Item | Valor |
|---|---|
| Campo `Cliente` no padrão | `EduardoESM` |
| Status | Ativo |
| Funis | `Diagnóstico Médico` (conferir se é o nome usado nas campanhas, quando elas forem mapeadas) |
| Pasta no n8n | `EduardoESM` (`rDiKOZX9TVZSvgsM`) |
| Briefing | — |
| Contatos | Eduardo Mezzavilla (dono) |
| Banco de dados | Supabase `EduardoSM`: guia em [`../banco-de-dados-eduardosm.md`](../banco-de-dados-eduardosm.md) |

## 2. Funis

### 2.1 Diagnóstico Médico
| Item | Valor |
|---|---|
| Origem do lead | Anúncio ou e-mail → formulário no site → conversa no WhatsApp → Diagnóstico de Tráfego Gratuito. Público: médico dono de consultório ou clínica |
| Métrica principal | Formulário concluído (lead). Agendamento e venda ainda sem registro estruturado |
| Campanhas Meta | A mapear |
| Página | [metodo-odr.vercel.app/eduardo/diagnostico-medico](https://metodo-odr.vercel.app/eduardo/diagnostico-medico) (código no repositório do site, [`metrics-odr/agente-webdesigner`](https://github.com/metrics-odr/agente-webdesigner), antes `sites`, pasta `eduardo/diagnostico-medico`) |
| Fluxos n8n | `Flow \| EduardoESM \| Diagnóstico Médico \| Formulário > Sheets + Supabase - Registra lead do diagnóstico` |
| Abas da planilha | `Leads Diagnóstico Médico` |
| Aviso | E-mail para `eduardomezzavilla@gmail.com` a cada lead gravado (assunto `NOVO LEAD 💌`; HTML; corpo: Nome, Email, Telefone clicável (abre `wa.me/<dígitos>`), bloco "Respostas do Formulário" (campos preenchidos) e bloco "UTMs" (`utm_source`, `utm_campaign`, `utm_medium`, `utm_term`, `utm_content` preenchidos). Todo texto vindo do formulário é escapado). Depois do envio, o nó `Marcar e-mail como importante` aplica `IMPORTANT`, `STARRED` e `CATEGORY_PERSONAL` |
| Regras | Exige nome, e-mail, WhatsApp e `event_id` (senão responde 400). O payload bruto é guardado numa data table **antes** de processar. Grava primeiro na planilha (1º backup) e depois no Supabase (função `registrar_lead`); falha no Supabase **não** derruba a resposta 200 (fica no histórico como `planilha_ok_supabase_falhou`); falha na planilha responde 500. Sem anti-duplicata na planilha (reenvio com o mesmo `event_id` não duplica no banco, mas duplica a linha na planilha). Data no fuso America/Sao_Paulo. CORS liberado só para `metodo-odr.vercel.app`. Grava todos os UTMs (`utm_*` extras vão em `utm_outros`) |

## 3. Contas e sistemas
### 3.1 Meta Ads
Conforme [`../contas.md`](../contas.md): business `Edu - Tráfego Pago` (`2970383806470035`), conta `Eduardo - Funis` (`859691539687805`, BRL), "assumida como ESM funis; confirmar". Pixel, página e Instagram: a mapear.

### 3.2 CRM
Nenhum. O banco de leads, agendamentos e vendas será o Supabase `EduardoSM` (ver o guia).

### 3.3 Hospedagem e banco
| Item | Valor |
|---|---|
| Site | Vercel, projeto `meus-sites`, domínio `metodo-odr.vercel.app` |
| Banco | Supabase `EduardoSM` (São Paulo, plano gratuito), organização `MetricsODR`: [painel](https://supabase.com/dashboard/project/cbriazmvijhbvuxvbhrq) |

### 3.4 WhatsApp API oficial (Meta Cloud API) — em implantação
Objetivo (ordem do Eduardo, 03/12/2026): automações no n8n sobre a Cloud API, **coexistência** com o app WhatsApp Business no mesmo número e, no futuro, uma ferramenta própria integrada à API oficial.

| Item | Valor |
|---|---|
| App Meta | `EduardoSM API Oficial` (criado em 03/12/2026, modo desenvolvimento, caso de uso "Connect with customers through WhatsApp") |
| Portfólio empresarial (BM) | `Edu - Tráfego Pago` (`2970383806470035`), **não verificado, aguardando aprovação da Meta** (03/12/2026) |
| Número de teste da Meta | +1 (555) 153-9921 (envia para até 5 destinatários cadastrados) |
| Phone Number ID (teste) | `1403371279535108` |
| Messaging account ID / WABA (teste) | `1178287961317819` |
| Access token | **Não gerado ainda.** Quando gerar: usuário do sistema no BM, permissões `whatsapp_business_messaging` e `whatsapp_business_management`; guardar como credencial do n8n (nome sugerido: `Cred \| EduardoESM \| WhatsApp Cloud API - token`), nunca no repositório |
| Número real | **Banido** pelo WhatsApp logo após criar a conta (03/12/2026); aguardando a revisão. Não conectar à API enquanto estiver banido |
| Webhook | Receptor criado e publicado em 03/12/2026 (fluxo `IQWXn2KwIU92egZV`, seção 5): `https://n8n.srv2164786.hstgr.cloud/webhook/eduardoesm-geral-whatsapp-datatable-webhooks-cloud-api-5b8e2d70a9c4`. Mesmo caminho para GET (verificação da Meta) e POST (eventos). Token de verificação: escrito no nó `Token de verificação confere?` do fluxo (não fica no repositório). Por ora só grava o payload bruto no histórico; a gravação no Supabase espera a aprovação das tabelas. A Meta aceita uma URL de webhook por app, então este receptor é o ponto único e o n8n e a futura ferramenta leem do banco. Campo a assinar: `messages` (e o eco das mensagens do app, para a coexistência) |

Os IDs acima são identificadores, não segredos. Os do número de teste serão substituídos pelos do número real quando ele for liberado.

## 4. Planilhas
| Planilha | Link / ID | Compartilhada com a conta de serviço? |
|---|---|---|
| [`ESM \| Torre de Controle`](https://docs.google.com/spreadsheets/d/1wPGXP5l0SjAon8VQ1vj-778l48zgn9kTAsSBtl1Xhl0/edit) (`1wPGXP5l0SjAon8VQ1vj-778l48zgn9kTAsSBtl1Xhl0`) | Planilha geral do Eduardo, com várias abas | Sim, Editor (gravação testada em 01/12/2026) |

| Aba | Colunas (ordem) | Quem preenche |
|---|---|---|
| [`Leads Diagnóstico Médico`](https://docs.google.com/spreadsheets/d/1wPGXP5l0SjAon8VQ1vj-778l48zgn9kTAsSBtl1Xhl0/edit#gid=384080503) (gid `384080503`) | A Data/Hora, B Nome, C E-mail, D WhatsApp, E Especialidade, F Instagram, G Quem faz o tráfego, H Investimento mensal, I Acompanhamento, J Incômodos, K Mensagem, L `utm_source`, M `utm_medium`, N `utm_campaign`, O `utm_content`, P `utm_term`, Q `utm_id`, R `utm_outros`, S `fbclid`, T `gclid`, U `ttclid`, V `fbp`, W `fbc`, X Página, Y Referrer, Z `event_id`, AA Tempo de preenchimento (s) | Workflow do formulário (27 colunas, cabeçalho na linha 1) |

As demais abas (`Leads`, `Pesquisa`, `TypeBot`, `CRM`, `Vendas`, campanhas e extrações) são anteriores a esta documentação e **não foram verificadas**: não alterar sem ler antes.

Chave para cruzar com o banco: `event_id` (e-mail e WhatsApp, padronizados).

## 5. Ativos no n8n (inventário único deste cliente)
### Fluxos
| Nome | ID | Webhook de produção | Onde está configurado na origem | Status |
|---|---|---|---|---|
| `Flow \| EduardoESM \| Diagnóstico Médico \| Formulário > Sheets + Supabase - Registra lead do diagnóstico` | [`RFRgytKwUZ31zHml`](https://n8n.srv2164786.hstgr.cloud/workflow/RFRgytKwUZ31zHml) | `https://n8n.srv2164786.hstgr.cloud/webhook/eduardoesm-diagnostico-medico-formulario-sheets-supabase-leads-9c4e1a7b3d20` (o caminho antigo `esm-diagnostico-medico-leads-...` responde 404) | Constante `ENDPOINT` em `eduardo/diagnostico-medico/app.js` (repositório do site) | Publicado |
| `Flow \| EduardoESM \| Geral \| Agendado > Supabase - Mantém projeto ativo` | [`uSpzxE1lp49kL6uO`](https://n8n.srv2164786.hstgr.cloud/workflow/uSpzxE1lp49kL6uO) | — (agendado, a cada 6 horas) | Chama a função `keepalive()` do Supabase pela API; usa a chave **publicável** (pública por natureza) no próprio nó | Publicado |
| `Flow \| EduardoESM \| Geral \| WhatsApp > Data table - Guarda webhooks da Cloud API` | [`IQWXn2KwIU92egZV`](https://n8n.srv2164786.hstgr.cloud/workflow/IQWXn2KwIU92egZV) | `https://n8n.srv2164786.hstgr.cloud/webhook/eduardoesm-geral-whatsapp-datatable-webhooks-cloud-api-5b8e2d70a9c4` (GET verifica, POST recebe) | A configurar em Meta → caso de uso WhatsApp → Configuração → Webhooks | Publicado (03/12/2026) |

### Data tables
| Nome | ID | Colunas | Para quê |
|---|---|---|---|
| `Table \| EduardoESM \| Diagnóstico Médico \| Webhooks recebidos (histórico)` | `tDpXcSN2enO1wS4x` | `evento_id` (= `event_id` do formulário), `origem`, `status` (`recebido`, `gravado`, `planilha_ok_supabase_falhou`, `erro`), `detalhe`, `recebido_em`, `processado_em`, `payload` (JSON bruto) | Guarda o envio bruto antes de processar (`padrao-n8n.md` §2.7) e o resultado de cada gravação |
| `Table \| EduardoESM \| Geral \| WhatsApp webhooks recebidos (histórico)` | `yJadnUteGWrnjtEm` | `tipo` (campo do webhook: `messages`, eco do app etc.), `wamid`, `status`, `recebido_em`, `payload` (JSON bruto) | Guarda todo evento da Cloud API antes de processar (`padrao-n8n.md` §2.7) |

### Credenciais
| Nome | Onde fica | Status |
|---|---|---|
| `Cred \| ESM \| Google Service Account account` (`6deuhYvp4Sfr43Qc`; é a credencial compartilhada de [`../setup-geral.md`](../setup-geral.md) §2) | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials) | Ativa |
| `Cred \| Agencia \| Gmail OAuth2 - eduardomezzavilla` (`TRtdTglt3AxFjZcR`, tipo Gmail OAuth2 API). Usada pelo nó de e-mail de lead novo. Cliente OAuth no Google Cloud: projeto `DataAnalysis`, Google Auth Platform, app em produção. Se o Google revogar o acesso, refazer "Sign in with Google" nessa credencial | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials) | Ativa |
| Credencial genérica `Google account` (Google OAuth2 API, criada por engano em 01/12/2026) | Mesma lista | **Sem uso: pode apagar** |
| Token da função `registrar_lead` (guardado no Supabase, schema `private`, tabela `segredos`) | Está escrito **no nó `Registrar no Supabase`** do workflow do formulário (não está neste repositório). O n8n não tinha credencial do Supabase e não dá para criar credencial pelas ferramentas | **Mover para uma credencial do n8n** |

## 6. Payloads conhecidos
**Formulário → webhook** (`POST`, `Content-Type: application/json`, confirmado com envio real de teste em 01/12/2026):

```json
{
  "form": "diagnostico-medico",
  "event_id": "<uuid gerado no navegador>",
  "submitted_at": "<ISO 8601>",
  "elapsed_ms": 42000,
  "answers": {
    "nome": "", "email": "", "whatsapp": "+55...", "especialidade": "", "instagram": "@...",
    "trafego": "", "investimento": null, "acompanhamento": "",
    "incomodos": ["...", "Outro: ..."], "mensagem": null
  },
  "utm": { "utm_source": "", "utm_id": "", "fbclid": "", "gclid": "" },
  "fbp": null, "fbc": "fb.1....", "page_url": "", "referrer": null
}
```

- `investimento` vem `null` quando a pessoa responde "Ninguém, ainda não invisto" (a pergunta é pulada).
- `utm` traz qualquer parâmetro `utm_*` presente no link, mais `fbclid`, `gclid` e `ttclid`.
- Respostas do webhook: `200 {"ok":true}` (planilha gravada; o Supabase pode ter falhado, ver o histórico), `400` (nome, e-mail, WhatsApp ou `event_id` vazio) e `500` (falha ao gravar na planilha). O navegador só lê a resposta se a origem for `https://metodo-odr.vercel.app`.

## 7. Como testar sem sujar dados reais
- Preencher o formulário com nome `TESTE ...` e e-mail `teste@exemplo.com`, ou enviar o JSON acima por `curl`.
- Nome começando com `TESTE` ou e-mail `@exemplo.com` fazem a função `registrar_lead` marcar o lead como `qualidade = 'teste'` automaticamente.
- Depois, **apagar a linha de teste** em três lugares: aba `Leads Diagnóstico Médico` (limpar o intervalo da linha), tabelas `leads`/`contatos` do Supabase (`delete ... where event_id like 'TESTE%'` ou pelo e-mail de teste) e a linha na data table de histórico (não há ferramenta de apagar linha: apagar à mão no n8n).
- Cada teste completo dispara o e-mail `NOVO LEAD` para o Eduardo.
- Em 01/12/2026 foram feitos 2 testes; em 02/12/2026, os testes do banco e do fluxo (2 linhas de teste continuam na data table de histórico: `TESTE E2E Claude` e `TESTE-FALHA-SUPABASE`).

## 8. Acessos
| Data | O quê | Com quem / qual conta |
|---|---|---|
| 01/12/2026 | Projeto Supabase `EduardoSM` criado | Organização `MetricsODR` (conector Supabase do claude.ai) |
| 01/12/2026 | Site publicado na Vercel com o domínio `metodo-odr.vercel.app` | Projeto `meus-sites`, conector Vercel do claude.ai |

## 9. Legado
Abas antigas da planilha (`Leads`, `Pesquisa`, `TypeBot`, `CRM`, `Vendas`): origem e automações **não verificadas**. O formulário atual não escreve nelas.

## 10. Pendências
- [x] Workflows renomeados para o padrão, movidos para a pasta `EduardoESM` e caminho do webhook padronizado (02/12/2026).
- [x] Payload bruto guardado numa data table antes de processar (02/12/2026). Com o workflow despublicado ou o n8n fora do ar o envio ainda se perde (limitação do n8n).
- [x] Lead gravado também no Supabase, pela função `registrar_lead` (02/12/2026). Decisões ainda abertas na seção 13 do [guia do banco](../banco-de-dados-eduardosm.md).
- [x] `event_id` do formulário agora é gerado uma vez por sessão (02/12/2026).
- [ ] **Mover o token** da função `registrar_lead` do nó `Registrar no Supabase` para uma credencial do n8n.
- [ ] Renomear a credencial `Cred | ESM | Google Service Account account` para `Cred | Agencia | Google SA - automations` (à mão em Credenciais; sem ferramenta).
- [ ] A planilha duplica a linha se o mesmo envio chegar duas vezes (o banco não); avaliar anti-duplicata por `event_id`.
- [ ] Apagar à mão as 2 linhas de teste da data table de histórico.
- [ ] Barreira anti-robô (Turnstile ou token) no webhook, antes de divulgar o link em escala.
- [ ] Mapear campanhas Meta, pixel e Instagram do funil.
- [ ] Alerta quando o keep-alive do Supabase falhar (a credencial Gmail já existe e pode ser reutilizada).
- [ ] Criar no Gmail o filtro `from:eduardomezzavilla@gmail.com subject:"NOVO LEAD"` com "Nunca enviar para Spam" e "Marcar como importante" (passo manual do Eduardo).
- [ ] Apagar o fluxo `N4flgxSrT1vUJ4G1` (uso único, inativo, sem efeito).
- [ ] Apagar a credencial `Google account` (genérica, sem uso) no n8n.
- [ ] Aviso por e-mail não é enviado se a gravação na planilha falhar (lead perdido sem alerta); resolvido pelo payload bruto em data table (pendência acima) ou por um alerta de erro.
- [ ] **WhatsApp API oficial:** aguardar aprovação da BM e a revisão do número banido; se a revisão falhar, usar chip físico de operadora, aquecer no app WhatsApp Business e só depois conectar.
- [ ] **WhatsApp API oficial:** cadastrar o celular pessoal como destinatário do número de teste e validar o `hello_world` (Meta, Step 1 do caso de uso).
- [ ] **WhatsApp API oficial:** gerar token permanente (usuário do sistema) e guardar como credencial do n8n.
- [x] **WhatsApp API oficial:** receptor do webhook criado e publicado no n8n (03/12/2026), testado com GET e POST.
- [ ] **WhatsApp API oficial:** configurar a URL e o token de verificação na Meta e assinar o campo `messages`.
- [ ] **WhatsApp API oficial:** propor e criar as tabelas de conversas e mensagens no Supabase (ler o guia do banco antes e mostrar as tabelas ao Eduardo).
- [ ] **WhatsApp API oficial:** validar a assinatura `X-Hub-Signature-256` no receptor (precisa do app secret como credencial do n8n).
- [ ] Apagar à mão a linha de teste `wamid.TESTE-CLAUDE` da data table `yJadnUteGWrnjtEm` (sem ferramenta de apagar linha).
- [ ] Gerar novo token: o token temporário apareceu em print no chat (03/12/2026) e não deve ser usado.
- [ ] **WhatsApp API oficial:** confirmar a disponibilidade da coexistência (Embedded Signup) para o app e o número antes de migrar o número real.

## 11. Histórico de mudanças
| Data | Mudança |
|---|---|
| 01/12/2026 | Formulário Diagnóstico Médico publicado em `metodo-odr.vercel.app/eduardo/diagnostico-medico` |
| 01/12/2026 | Aba `Leads Diagnóstico Médico` criada (27 colunas) e workflow `Formulário > Sheets` publicado, com todos os UTMs |
| 02/12/2026 | **Aviso por e-mail de lead novo** no fluxo `RFRgytKwUZ31zHml`: nó `Enviar e-mail de lead novo` (Gmail), ligado depois da gravação na planilha, em ramo paralelo com `onError: continueRegularOutput` (falha no e-mail não afeta a gravação nem o 200). Formato do corpo definido pelo Eduardo (Nome, Email, Telefone, UTMs preenchidos). Destino `eduardomezzavilla@gmail.com`, texto simples (sem HTML, por causa de conteúdo digitado no formulário). Testado com lead fictício: e-mail enviado (SENT/INBOX) e linha de teste removida |
| 02/12/2026 | E-mail passou a HTML com telefone clicável no WhatsApp, respostas do formulário e UTMs; nó `Marcar e-mail como importante` (importante + estrela + aba Principal). Credencial Gmail **não tem escopo para filtros** (403 `ACCESS_TOKEN_SCOPE_INSUFFICIENT`): o filtro "nunca spam" é manual no Gmail. Fluxo [`N4flgxSrT1vUJ4G1`](https://n8n.srv2164786.hstgr.cloud/workflow/N4flgxSrT1vUJ4G1) (uso único, inativo) ficou sem efeito e pode ser apagado |
| 01/12/2026 | Projeto Supabase `EduardoSM` criado; função `keepalive()` e workflow de keep-alive (a cada 6 horas) publicados |
| 01/12/2026 | Guia do banco criado em [`../banco-de-dados-eduardosm.md`](../banco-de-dados-eduardosm.md) |
| 02/12/2026 | **Banco criado no Supabase**: 7 tabelas (`funis`, `perguntas`, `contatos`, `leads`, `respostas`, `agendamentos`, `vendas`), função `registrar_lead` (normalização, dedup por e-mail/telefone, fusão de contatos, qualidade), funil `diagnostico-medico` com 10 perguntas e a pergunta `acompanhamento` na versão 2 (opções mudaram no formulário). RLS ligada, sem acesso público às tabelas |
| 02/12/2026 | Workflow do formulário reescrito: data table de histórico (`tDpXcSN2enO1wS4x`), gravação no Supabase depois da planilha, marcação do resultado no histórico, `event_id` obrigatório; renomeado, movido para a pasta `EduardoESM` e com novo caminho de webhook. Aviso por e-mail mantido. Keep-alive renomeado para o padrão. Site atualizado (novo `ENDPOINT` e `event_id` por sessão) e publicado em produção. Testado de ponta a ponta (planilha, histórico e banco) e o caminho de falha do Supabase; testes apagados |
| 03/12/2026 | **WhatsApp API oficial:** app Meta `EduardoSM API Oficial` criado no BM `Edu - Tráfego Pago` (não verificado), número de teste reivindicado e IDs registrados na seção 3.4. Token não gerado. Número real banido, aguardando revisão |
| 03/12/2026 | **WhatsApp API oficial:** criados o fluxo receptor `IQWXn2KwIU92egZV` (pasta `EduardoESM`) e a data table de histórico `yJadnUteGWrnjtEm`. Verificação GET testada (200 com token certo, 403 com errado) e POST de teste gravado. Ainda não ligado na Meta |
