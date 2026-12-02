# Eduardo ESM (operação própria)

> **Nunca** gravar valores de tokens ou senhas: só o nome e o local da credencial.
> Arquivo criado em 01/12/2026, **depois** de os ativos já existirem (o `padrao-n8n.md` pede criar antes). O nome do campo `Cliente` e o nome do funil abaixo são **provisórios**, até o Eduardo confirmar.

Atualizado em 01/12/2026.

## 1. Resumo
| Item | Valor |
|---|---|
| Campo `Cliente` no padrão | `EduardoESM` (**provisório, a confirmar**). Os ativos de hoje usam `ESM`, fora do padrão |
| Status | Ativo |
| Funis | `Diagnóstico Médico` (nome provisório: confirmar o nome usado nas campanhas) |
| Pasta no n8n | Nenhuma (raiz do projeto pessoal) |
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
| Página | [metodo-odr.vercel.app/eduardo/diagnostico-medico](https://metodo-odr.vercel.app/eduardo/diagnostico-medico) (código em [`metrics-odr/sites`](https://github.com/metrics-odr/sites), pasta `eduardo/diagnostico-medico`) |
| Fluxos n8n | `Flow \| ESM \| Diagnóstico Médico \| Formulário > Sheets - Registra lead do diagnóstico` |
| Abas da planilha | `Leads Diagnóstico Médico` |
| Regras | Exige nome, e-mail e WhatsApp (senão responde 400). Sem anti-duplicata na planilha. Data no fuso America/Sao_Paulo. CORS liberado só para `metodo-odr.vercel.app`. Grava todos os UTMs (`utm_*` extras vão em `utm_outros`) |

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

### 3.4 Brevo (e-mail)
- Conta no plano Free (300 envios/dia). Domínio `eduardomezzavilla.com.br` autenticado (DKIM, DMARC e código Brevo na Cloudflare; SPF inclui `spf.brevo.com`). Remetente `Eduardo Mezzavilla <contato@eduardomezzavilla.com.br>` (id 2).
- Listas: Médicos (5, ~16,2 mil contatos), `Diagnóstico | Fila` (12, gatilho), `Diagnóstico | Email 01 enviado` (13, marca quem já recebeu e servirá de gatilho do Email 02).
- Automação [`Funil Diagnóstico Lista Médica (v2)`](https://app.brevo.com/automation/edit/3) (id 3, ativa): entrada na lista 12 > Email 01 (template 9, cópia 10; botão com UTMs `Brevo / Email / Diagnostico / Email / Email-01`, janela seg a sex 09:00 a 17:00 de Brasília) > adiciona à lista 13. A automação antiga (id 2) está pausada e a `Automação #1` (id 1) inativa.
- Próximos e-mails: nova automação disparada pela lista 13, com `utm_content` Email-02, Email-03 etc., na ordem dos e-mails.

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
| `Flow \| ESM \| Diagnóstico Médico \| Formulário > Sheets - Registra lead do diagnóstico` | [`RFRgytKwUZ31zHml`](https://n8n.srv2164786.hstgr.cloud/workflow/RFRgytKwUZ31zHml) | `https://n8n.srv2164786.hstgr.cloud/webhook/esm-diagnostico-medico-leads-7f3a9c1e5b2d` | Constante `ENDPOINT` em `eduardo/diagnostico-medico/app.js` (repositório `sites`) | Publicado |
| `Flow \| ESM \| Infra \| Agenda > Supabase - Mantém projeto EduardoSM ativo` | [`uSpzxE1lp49kL6uO`](https://n8n.srv2164786.hstgr.cloud/workflow/uSpzxE1lp49kL6uO) | — (agendado, a cada 6 horas) | Chama a função `keepalive()` do Supabase pela API; usa a chave **publicável** (pública por natureza) no próprio nó | Publicado |
| `Flow \| EduardoESM \| Diagnóstico Médico \| Agendado > Brevo - Move lote diário para a fila` | [`FvprpUowYSrzyGDH`](https://n8n.srv2164786.hstgr.cloud/workflow/FvprpUowYSrzyGDH) | — (agendado, dias úteis 08:30 de Brasília) | Move 100/dia (+25/dia após 5 dias úteis, teto 250) de contatos da lista Médicos (id 5) para a lista Fila (id 12) da Brevo; avanço (`dia`, `offset`) em static data; avisa falha por Gmail | Publicado |
| `Flow \| EduardoESM \| Diagnóstico Médico \| Manual > Brevo - Cria listas da fila de envio` | [`wwMogNjBxZxDyG2c`](https://n8n.srv2164786.hstgr.cloud/workflow/wwMogNjBxZxDyG2c) | — (manual, uso único, já executado) | Criou as listas Fila (12) e Email 01 enviado (13). Não rodar de novo | Não publicado |

### Data tables
Nenhuma. Falta criar o histórico de payload bruto (ver pendências).

### Credenciais
| Nome | Onde fica | Status |
|---|---|---|
| `Cred \| ESM \| Google Service Account account` (`6deuhYvp4Sfr43Qc`; é a credencial compartilhada de [`../setup-geral.md`](../setup-geral.md) §2) | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials) | Ativa |
| `Cred \| EduardoESM \| Brevo API - eduardomezzavilla` (`GBXcH7SI8jTL5275`, Header Auth `api-key`; chave da aba **API Keys** da Brevo, nunca a da aba SMTP) | [Credenciais do n8n](https://n8n.srv2164786.hstgr.cloud/home/credentials) | Ativa. Em 02/12/2026 o Eduardo desativou o bloqueio de IPs não autorizados **para chaves de API** na Brevo ([Security](https://app.brevo.com/security/authorised_ips)); o IP do n8n (`187.53.116.213`) continua na lista de autorizados. Chaves SMTP seguem com o bloqueio desativado |
| Chave `service_role` do Supabase | Ainda não criada no n8n: será necessária quando o workflow passar a gravar no banco | Pendente |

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
- Respostas do webhook: `200 {"ok":true}`, `400` (nome, e-mail ou WhatsApp vazio) e `500` (falha ao gravar na planilha). O navegador só lê a resposta se a origem for `https://metodo-odr.vercel.app`.

## 7. Como testar sem sujar dados reais
- Preencher o formulário com nome `TESTE ...` e e-mail `teste@exemplo.com`, ou enviar o JSON acima por `curl`.
- Depois, **apagar a linha de teste** na aba `Leads Diagnóstico Médico` (limpar o intervalo da linha). Quando o banco existir, marcar o lead com `qualidade = 'teste'`.
- Em 01/12/2026 foram feitos 2 testes (um por `curl`, um pelo navegador) e as linhas foram removidas.

## 8. Acessos
| Data | O quê | Com quem / qual conta |
|---|---|---|
| 01/12/2026 | Projeto Supabase `EduardoSM` criado | Organização `MetricsODR` (conector Supabase do claude.ai) |
| 01/12/2026 | Site publicado na Vercel com o domínio `metodo-odr.vercel.app` | Projeto `meus-sites`, conector Vercel do claude.ai |

## 9. Legado
Abas antigas da planilha (`Leads`, `Pesquisa`, `TypeBot`, `CRM`, `Vendas`): origem e automações **não verificadas**. O formulário atual não escreve nelas.

## 10. Pendências
- [ ] Confirmar o campo `Cliente` (proposta: `EduardoESM`) e o nome do `Funil`; **renomear** os dois workflows para o padrão `Flow | <Cliente> | <Funil> | <Origem> > <Destino> - <Ação>` (o de keep-alive usa `Agendado` como origem) e **criar a pasta** no n8n, se for o caso.
- [ ] Guardar o **payload bruto** do formulário numa data table de histórico antes de gravar na planilha (`padrao-n8n.md` §2.7); hoje, com o workflow despublicado ou o n8n fora do ar, o envio se perde.
- [ ] Gravar o lead também no Supabase (depende das decisões da seção 13 do [guia do banco](../banco-de-dados-eduardosm.md)).
- [ ] Corrigir o `event_id` do formulário: hoje é gerado a cada tentativa de envio; deve ser gerado uma vez por sessão.
- [ ] Barreira anti-robô (Turnstile ou token) no webhook, antes de divulgar o link em escala.
- [ ] Mapear campanhas Meta, pixel e Instagram do funil.
- [ ] Alerta quando o keep-alive do Supabase falhar.

## 11. Histórico de mudanças
| Data | Mudança |
|---|---|
| 01/12/2026 | Formulário Diagnóstico Médico publicado em `metodo-odr.vercel.app/eduardo/diagnostico-medico` |
| 01/12/2026 | Aba `Leads Diagnóstico Médico` criada (27 colunas) e workflow `Formulário > Sheets` publicado, com todos os UTMs |
| 01/12/2026 | Projeto Supabase `EduardoSM` criado; função `keepalive()` e workflow de keep-alive (a cada 6 horas) publicados |
| 01/12/2026 | Guia do banco criado em [`../banco-de-dados-eduardosm.md`](../banco-de-dados-eduardosm.md) |
| 02/12/2026 | Brevo ligada: domínio autenticado, template do Email 01 corrigido (botão com UTMs, descadastro, remetente do domínio), listas Fila e Email 01 enviado criadas, automação v2 ativada e fluxo n8n do lote diário publicado; primeiro lote de 100 contatos enviado à fila |
| 02/12/2026 | Bloqueio de IPs não autorizados desativado para chaves de API da Brevo (decisão do Eduardo), para o fluxo do n8n não parar se o IP do servidor mudar. A chave fica só na credencial do n8n |
