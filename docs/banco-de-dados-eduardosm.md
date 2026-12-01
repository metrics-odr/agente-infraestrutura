# Banco de dados EduardoSM (Supabase)

Guia de uso, ajuste e implementação futura do banco próprio do Eduardo (leads, funis, agendamentos e vendas). Vale só para a operação dele: cada cliente futuro terá banco e infraestrutura próprios.

> **Segurança:** nunca gravar aqui o valor de chaves, senhas ou tokens, só o nome e o local. A chave `service_role` e o token de acesso pessoal do Supabase ficam só nas credenciais do n8n. Regra do [`CLAUDE.md`](../CLAUDE.md).

Atualizado em 01/12/2026.

---

## 1. Estado atual e como usar este guia

Hoje o banco só tem a infraestrutura de keep-alive: as 7 tabelas de negócio estão **desenhadas, mas ainda não foram criadas**.

| Item | Estado |
|---|---|
| Projeto Supabase `EduardoSM` (região São Paulo, plano gratuito) | Criado e ativo: [painel](https://supabase.com/dashboard/project/cbriazmvijhbvuxvbhrq) |
| Tabela `keepalive_ping` e função `keepalive()` | Criadas e funcionando |
| Workflow n8n de keep-alive (a cada 6 horas) | Publicado: [abrir](https://n8n.srv2164786.hstgr.cloud/workflow/uSpzxE1lp49kL6uO) |
| Tabelas `contatos`, `leads`, `funis`, `perguntas`, `respostas`, `agendamentos`, `vendas` | Desenhadas, não criadas |
| Formulário Diagnóstico Médico até a planilha | No ar: [formulário](https://metodo-odr.vercel.app/eduardo/diagnostico-medico) · [workflow](https://n8n.srv2164786.hstgr.cloud/workflow/RFRgytKwUZ31zHml) |
| Gravação do formulário no Supabase | Ainda não existe |

As seções 2 a 5 explicam o modelo, as 6 a 8 trazem receitas e consultas, e as 9 a 12 cobrem segurança e operação. Os trechos de SQL são exemplos com os nomes propostos e **ainda não foram executados**: conferir os nomes reais antes de rodar. O que depende de decisão do Eduardo está marcado com **[a confirmar]** e listado na seção 13.

---

## 2. Glossário

O banco separa **a pessoa** (contato) de **cada cadastro dela** (lead): a mesma pessoa pode ter vários leads, todos ligados ao mesmo contato.

| Termo | O que é | Exemplo |
|---|---|---|
| **Contato** | A pessoa, uma única vez. Quem tem o mesmo e-mail ou o mesmo telefone é o mesmo contato | Dr. Thiago Silva |
| **Lead** | Um cadastro em um funil, com as respostas e os UTMs daquele momento. Pode repetir para o mesmo contato | Thiago preencheu o Diagnóstico Médico vindo de um anúncio |
| **Funil** | Uma página ou formulário de captação | `diagnostico-medico` |
| **Nicho** | O público do funil (coluna de texto em `funis`) | médicos |
| **Pergunta** | Uma pergunta de um funil, com versão | "Qual a sua especialidade?" |
| **Resposta** | O que um lead respondeu a uma pergunta | Dermatologia |
| **Agendamento** | Uma reunião marcada (por exemplo, o Diagnóstico Gratuito) | 10/12, 15h, agendado |
| **Venda** | Algo vendido a um contato, registrado pelo Eduardo | R$ 5.000, mentoria |
| **UTM** | Parâmetros do link do anúncio que dizem de onde veio o lead | `utm_campaign`, `utm_content` |
| **Qualidade** | Marca de cada contato e lead: ok, suspeito, spam ou teste | spam |
| **Payload bruto** | O envio original, exatamente como chegou, guardado no lead | JSON do formulário |

---

## 3. Arquitetura e fluxo dos dados

O formulário envia ao n8n, que grava primeiro na planilha e depois no Supabase, enquanto um segundo workflow mantém o projeto ativo.

```mermaid
flowchart LR
    F["Formulário (site)<br/>valida no navegador e envia o JSON"] --> W["Webhook do n8n<br/>confere nome, e-mail e WhatsApp"]
    W --> P["Planilha Google<br/>grava a linha antes (1º backup)"]
    P --> S[("Supabase EduardoSM<br/>função de registro, 7 tabelas, RLS")]
    A["Agenda do n8n<br/>a cada 6 horas chama keepalive()"] --> S
    V["Eduardo registra<br/>vendas e agendamentos (a confirmar)"] --> S
    S --> R["Consultas SQL<br/>relatórios (só qualidade = ok)"]
```

Hoje o fluxo termina na planilha: a gravação no Supabase e o registro de vendas e agendamentos ainda serão construídos. **Planejado:** se o Supabase falhar, o formulário continua funcionando e a planilha guarda o lead.

---

## 4. As 7 tabelas

Sete tabelas guardam tudo, e **toda linha de toda tabela tem um `id` próprio e único**, gerado pelo banco e nunca reaproveitado. O tipo do id (número sequencial ou UUID) é **[a confirmar]**; este guia assume número sequencial.

| Tabela | O que guarda | Campos principais | Liga com |
|---|---|---|---|
| `funis` | Cada formulário ou página de captação | nome, slug (único), nicho, url, ativo | perguntas, leads |
| `perguntas` | As perguntas de cada funil, com versão | funil_id, versao, ordem, chave, texto, tipo, opcoes | funis, respostas |
| `contatos` | A pessoa | nome, email (único), telefone (único), instagram, estagio, qualidade, fundido_em_id | leads, agendamentos, vendas |
| `leads` | Um cadastro em um funil | contato_id, funil_id, event_id (único), status_envio, dados informados, UTMs, ids de clique, payload_bruto | contatos, funis, respostas |
| `respostas` | Uma resposta de um lead a uma pergunta | lead_id, pergunta_id, valor, valor_padronizado | leads, perguntas |
| `agendamentos` | Reuniões marcadas **[campos a confirmar]** | contato_id, lead_id, inicio_em, status, observacoes | contatos, leads, vendas |
| `vendas` | O que foi vendido, registrado pelo Eduardo **[campos a confirmar]** | contato_id, lead_id, agendamento_id, data_venda, valor, produto, observacoes | contatos, leads, agendamentos |

**Campos de rastreamento do lead:** `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `utm_id`, `utm_outros` (JSON com qualquer outro `utm_*`), `fbclid`, `gclid`, `ttclid`, `fbp`, `fbc`, `pagina`, `tempo_preenchimento_s`.

**Como se ligam:**

- Um contato tem vários leads, e cada lead pertence a um funil.
- As respostas ligam um lead a uma pergunta; múltipla escolha gera uma linha por opção marcada.
- Agendamento e venda pertencem a um contato e podem apontar para o lead de origem; a venda também pode apontar para o agendamento que a originou.
- Um contato juntado a outro guarda o id do que ficou em `fundido_em_id`.

![Modelo entidade-relacionamento enxuto (7 tabelas)](img/er-eduardosm-enxuto.png)

Código-fonte do diagrama (Mermaid): [`img/er-eduardosm-enxuto.mmd`](img/er-eduardosm-enxuto.mmd).

---

## 5. Regras que valem sempre

Estas regras definem como o banco trata cada dado; qualquer mudança futura deve respeitá-las ou alterá-las de propósito, por migração.

| Regra | O que significa na prática |
|---|---|
| **Um id por linha** | Toda tabela tem `id` como chave primária, gerado pelo banco; nenhum workflow digita ou sobrescreve id, e um id apagado não volta |
| **Mesmo e-mail ou telefone, mesmo contato** | Ao chegar um lead, o banco procura o e-mail e o telefone padronizados. Se achar um contato, reaproveita; se o e-mail casa com um contato e o telefone com outro, os dois são juntados (o mais antigo fica, o outro guarda `fundido_em_id`) **[a confirmar]** |
| **Lead pode repetir** | O mesmo contato pode ter vários leads, com UTMs diferentes. Cada um tem o seu id |
| **Reenvio não duplica** | O `event_id` de cada envio é único no lead: um clique repetido ou uma nova tentativa após timeout não cria outro lead |
| **UTM sempre bruto** | Os UTMs são guardados exatamente como chegaram; vazio vira nulo. A interpretação (canal, partes do nome da campanha) acontece em consultas, nunca na gravação |
| **Dado ruim é marcado, não apagado** | Spam, teste e dados suspeitos recebem a marca `qualidade` e ficam fora das métricas, mas continuam guardados |
| **Original preservado** | O lead guarda o envio original em `payload_bruto`, para reprocessar se as regras mudarem |
| **Horário universal** | Datas e horas são guardadas em UTC (`timestamptz`) e exibidas em São Paulo |
| **Dinheiro em reais** | Valores de venda são `numeric` com 2 casas, sempre BRL |

### Normalização por campo

| Campo | Regra |
|---|---|
| Nome | Remove espaços sobrando. Texto longo, com link, e-mail ou números fica marcado como suspeito, sem ser alterado |
| E-mail | Minúsculas, sem espaços, formato validado. Não remove `+apelido` nem pontos do Gmail. Domínio com provável erro de digitação (`gmail.con`) é marcado, não corrigido |
| Telefone | Só dígitos; aceita +55, 0055 e zero inicial; padrão final +55 + DDD + número. Confere o DDD e o nono dígito. Internacional é aceito e marcado. Número inválido é guardado como veio, mas **não** serve para identificar contato |
| Instagram | Extrai o usuário de link ou @, em minúsculas, formato validado |
| Respostas | Casadas com as opções da pergunta sem diferenciar acento, maiúscula ou pontuação ("Sim!" vira "Sim"). O que não casa é guardado e marcado para mapeamento |
| Datas antigas | As do formato dd/mm/aaaa entram à meia-noite, marcadas como hora desconhecida |

Duas decisões ainda abertas: aceitar ou tratar como suspeito o telefone internacional, e só marcar ou corrigir e-mail com erro de digitação **[a confirmar]**. O tratamento deve rodar numa função do próprio banco, chamada pelo n8n, para que formulário, planilhas antigas e futuros funis passem pelas mesmas regras.

---

## 6. Receitas passo a passo

Cada receita parte de uma tarefa comum; os trechos de SQL são exemplos que **ainda não foram executados**. Antes de qualquer receita que altere dados, ver a seção 8 (alterações seguras).

### 6.1 Criar um funil novo

1. Copiar a pasta de um funil existente no repositório do site (`<cliente>/<nome>/`, em [`metrics-odr/sites`](https://github.com/metrics-odr/sites)) e ajustar textos e perguntas.
2. Cadastrar o funil em `funis`, com o `slug` igual ao nome da pasta:

```sql
insert into funis (nome, slug, nicho, url)
values ('Diagnóstico Médico', 'diagnostico-medico', 'medicos',
        'https://metodo-odr.vercel.app/eduardo/diagnostico-medico');
```

3. Cadastrar cada pergunta em `perguntas`, na versão 1, com `chave`, `texto`, `tipo`, `ordem` e a lista `opcoes`.
4. No formulário, o envio leva o `slug` do funil e as respostas indexadas pela `chave` de cada pergunta.
5. No n8n, duplicar o workflow do formulário, trocar o caminho do webhook e a origem autorizada (CORS) para o endereço do novo site. Nomes e descrição seguem o [`padrao-n8n.md`](padrao-n8n.md).
6. Testar com um lead de teste, conferir contato, lead e respostas, e marcar o teste como `qualidade = 'teste'`.
7. Publicar e rodar o Lighthouse (meta: 90 ou mais em tudo, conforme o `CLAUDE.md` do repositório do site).

### 6.2 Mudar uma pergunta

1. Só ajuste de redação, sem mudar o sentido: editar o `texto` da versão atual.
2. Mudou o sentido ou as opções: criar uma nova linha em `perguntas` com a **mesma `chave`** e `versao + 1`.
3. O formulário passa a gravar na versão nova; as respostas antigas continuam ligadas à versão em que foram dadas.
4. Nos relatórios, agrupar pela `chave`, não pelo texto.

### 6.3 Adicionar um campo de rastreamento

1. Qualquer `utm_*` novo já chega e fica guardado em `utm_outros`, sem mudar nada.
2. Só promover o campo a coluna se for usá-lo sempre: criar uma migração com `alter table leads add column utm_exemplo text`, preencher o histórico a partir de `utm_outros` e atualizar a função de registro e o workflow do n8n.

### 6.4 Registrar um agendamento **[campos a confirmar]**

1. Achar o contato pelo e-mail ou telefone já padronizados.
2. Inserir em `agendamentos` com `contato_id`, `inicio_em` e `status`; se souber de qual cadastro veio, preencher `lead_id`.
3. Para mudar o estado (realizado, não compareceu, cancelado), alterar o `status` da mesma linha; não criar outra.

### 6.5 Registrar uma venda **[campos a confirmar]**

1. Achar o contato pelo e-mail ou telefone; sem contato existente, a venda não entra.
2. Inserir em `vendas` com `contato_id`, `data_venda`, `valor` e `produto`; preencher `lead_id` e `agendamento_id` quando souber a origem.
3. O tempo médio de fechamento (MTBA) não é guardado: sai da diferença entre `data_venda` e a data do primeiro lead do contato (consulta na seção 7).

### 6.6 Marcar spam ou teste

```sql
update leads set qualidade = 'spam' where id = 123;
update contatos set qualidade = 'spam' where id = 45;
```

Nunca apagar: as métricas filtram por `qualidade = 'ok'`, e o registro continua disponível para auditoria.

### 6.7 Juntar dois contatos duplicados

1. Escolher o contato que fica (o mais antigo).
2. Em uma única transação, mover leads, agendamentos e vendas do outro para ele (`update ... set contato_id = <fica> where contato_id = <sai>`).
3. Copiar para o contato que fica o e-mail ou telefone que ele não tinha, e preencher `fundido_em_id` no que saiu.
4. Conferir que e-mail e telefone continuam únicos e que as contagens de leads batem antes e depois.

### 6.8 Reprocessar leads quando uma regra mudar

1. Corrigir a função de tratamento por migração.
2. Reaplicar a função ao `payload_bruto` dos leads afetados, em lotes pequenos.
3. Comparar as contagens (contatos, leads, respostas) antes e depois.

### 6.9 Migrar o histórico das planilhas

1. Exportar as abas Leads, Pesquisa, TypeBot e CRM.
2. Remover spam e testes: a lista proposta tem 13 leads reais **[a confirmar]**.
3. Passar cada linha pela mesma função de tratamento do formulário, para que o histórico fique no mesmo padrão.
4. Datas antigas entram à meia-noite, marcadas como hora desconhecida; vendas antigas entram sem lead de origem.
5. Conferir: 13 contatos distintos, cada um com os leads das planilhas em que apareceu.

---

## 7. Consultas úteis em SQL

Com os dados ligados por contato, lead, agendamento e venda, as perguntas principais do negócio viram consultas curtas. Todas filtram `qualidade = 'ok'` para ignorar spam e testes, e **ainda não foram executadas** (as tabelas não existem).

**Leads por campanha e anúncio**

```sql
select utm_campaign, utm_content, count(*) as leads
from leads
where qualidade = 'ok'
group by utm_campaign, utm_content
order by leads desc;
```

**Funil lead, agendamento e venda por campanha** (cada contato conta na campanha do seu primeiro lead)

```sql
with primeiro as (
  select distinct on (contato_id) contato_id, utm_campaign
  from leads
  where qualidade = 'ok'
  order by contato_id, criado_em
)
select p.utm_campaign,
       count(*) as contatos,
       count(*) filter (where exists (
         select 1 from agendamentos a where a.contato_id = p.contato_id)) as com_agendamento,
       count(*) filter (where exists (
         select 1 from vendas v where v.contato_id = p.contato_id)) as compraram,
       coalesce(sum((select sum(v.valor) from vendas v
                     where v.contato_id = p.contato_id)), 0) as receita
from primeiro p
group by p.utm_campaign
order by receita desc;
```

Cada contato entra uma só vez, na campanha do primeiro lead, e a receita é somada por contato; assim, ligar leads, agendamentos e vendas não multiplica as linhas.

**Tempo médio de fechamento (MTBA), em dias**

```sql
select round(avg(v.data_venda - p.primeiro_lead::date), 1) as dias_ate_comprar
from vendas v
join (select contato_id, min(criado_em) as primeiro_lead
      from leads where qualidade = 'ok' group by contato_id) p
  on p.contato_id = v.contato_id;
```

**Respostas mais comuns de uma pergunta**

```sql
select r.valor_padronizado, count(*) as total
from respostas r
join perguntas p on p.id = r.pergunta_id and p.chave = 'investimento'
group by r.valor_padronizado
order by total desc;
```

**Contatos com mais de um lead** (reengajamento)

```sql
select contato_id, count(*) as leads
from leads
group by contato_id
having count(*) > 1
order by leads desc;
```

**Qualidade dos leads**

```sql
select qualidade, count(*) from leads group by qualidade;
```

---

## 8. Como alterar o banco com segurança

Toda mudança na **estrutura** do banco (tabela, coluna, trava, função) entra por uma migração com nome e data, nunca editada à mão no painel: assim o histórico mostra o que mudou e por quê.

### Como aplicar uma migração

1. Pelo Claude Code, usando a ferramenta de migrações do Supabase, que registra cada uma no histórico do projeto.
2. Pela linha de comando do Supabase (`supabase migration new` para criar e `supabase db push` para aplicar), com o projeto ligado.
3. O SQL Editor do painel serve para consultar dados; evitar usá-lo para mudar estrutura.

### Expandir, migrar, contrair

Para renomear ou trocar uma coluna sem derrubar o formulário:

1. **Expandir:** criar a coluna nova ao lado da antiga.
2. **Gravar nas duas:** atualizar a função de registro e o workflow para preencher as duas.
3. **Copiar:** preencher a coluna nova com os dados antigos.
4. **Trocar a leitura:** consultas e relatórios passam a usar a coluna nova.
5. **Contrair:** só depois de dias sem problema, remover a coluna antiga.

### Antes de qualquer mudança destrutiva (apagar, trocar tipo, deletar linhas)

1. Fazer backup: no plano gratuito não há download de backup do banco, então exportar a tabela para CSV ou planilha antes.
2. Rodar primeiro um `select` com a mesma condição, para ver exatamente quais linhas serão afetadas.
3. Executar dentro de uma transação (`begin; ...`), conferir as contagens e só então `commit` (ou `rollback`).
4. Só criar travas (único, obrigatório, formato) depois de limpar os dados que as violariam.

### O que mexer junto em cada mudança

| Mudança | Onde mexer |
|---|---|
| Nova coluna em `leads` | Migração, função de registro, mapeamento no workflow do n8n, consultas |
| Nova pergunta em um funil | Linha em `perguntas` e o formulário; o n8n não muda, pois as respostas vêm indexadas pela `chave` |
| Novo funil | Receita 6.1 |
| Nova regra de normalização | Função de tratamento e, depois, reprocessar os leads afetados (6.8) |
| Nova tabela | Migração com `id` próprio, RLS ligada (seção 9), e este guia atualizado |

### Nunca

- Reaproveitar ou editar um `id`.
- Mudar o tipo do `id` depois que houver dados.
- Apagar contato, lead ou funil sem checar o que aponta para ele.
- Testar com dados de verdade: usar leads com `qualidade = 'teste'`.

Um banco de cópia para testar mudanças (branching do Supabase) é recurso do plano Pro; no plano gratuito, testar com leads de teste e transação com `rollback`.

---

## 9. Segurança e acessos

O banco guarda dados pessoais de leads, então a regra é: **ninguém de fora lê nem escreve diretamente**; só o n8n, com a chave secreta, e o Eduardo, pelo painel.

### Chaves e o que cada uma pode

| Chave | O que alcança | Onde fica | Regra |
|---|---|---|---|
| **Publicável** (`sb_publishable_...`) | Só o que as políticas permitirem; hoje, apenas a função `keepalive()` | Pode ficar em página web e no n8n | Feita para ser pública; nunca dá acesso às tabelas |
| **service_role** (secreta) | Tudo, ignorando as travas de acesso | Só como credencial do n8n | Nunca no repositório, no formulário, em documento ou no chat |
| **Senha do banco e token de acesso pessoal** | Administração do projeto | Só com o Eduardo (e no n8n, se criarmos o vigia de reativação) | Nunca compartilhar; gerar de novo se vazar |

### Travas de acesso (RLS)

1. Toda tabela nova nasce com **RLS ligada** e sem política para `anon`: quem usa a chave pública não enxerga nada.
2. As escritas passam por uma função de registro chamada pelo n8n com a chave secreta.
3. Função exposta à API (como `keepalive()`) usa `security definer` com `search_path` vazio e `grant execute` só a quem precisa.
4. Depois de cada migração, rodar o Security Advisor do painel e tratar os alertas.

### O que é público por natureza

- **O repositório do site no GitHub está público:** nada secreto pode entrar nele.
- **O endereço do webhook do n8n** está no código do formulário, então qualquer pessoa pode enviá-lo direto. Ele aceita requisições de navegador só do domínio do site, exige nome, e-mail e WhatsApp, e a função de registro marca spam; uma barreira anti-robô (Turnstile) ou um token **[a confirmar]** fecha o restante.

### Boas práticas de conta

- Ativar verificação em duas etapas nas contas do Supabase, do GitHub e da Vercel.
- Se uma chave vazar, gerar outra no painel do Supabase e atualizar a credencial no n8n.
- Privacidade (LGPD): coletar só o necessário, manter o aviso de privacidade nas páginas de captura e, se alguém pedir a exclusão dos dados, apagar o contato e os leads e respostas dele, conferindo antes o que aponta para ele; confirmar com orientação jurídica o que precisa ser mantido (por exemplo, registros de venda).

---

## 10. Operação: plano gratuito, backup e monitoramento

No plano gratuito o maior risco é o projeto **pausar por falta de atividade**; o keep-alive do n8n evita isso, e o resto da operação é uma rotina curta de conferência.

### Pausa e keep-alive

- O Supabase pausa projetos gratuitos com pouca atividade no banco em 7 dias (a documentação fala em "algumas requisições por dia") e avisa o dono por e-mail cerca de uma semana antes. [Documentação oficial](https://supabase.com/docs/guides/platform/free-project-pausing).
- O workflow `Flow | ESM | Infra | Agenda > Supabase - Mantém projeto EduardoSM ativo` ([abrir](https://n8n.srv2164786.hstgr.cloud/workflow/uSpzxE1lp49kL6uO)) chama `keepalive()` a cada 6 horas, com 3 tentativas. Se o n8n ficar mais de uma semana fora do ar, o projeto pode pausar.
- Projeto pausado: abrir o [painel do Supabase](https://supabase.com/dashboard/project/cbriazmvijhbvuxvbhrq) e clicar em **Resume project**; a restauração pelo painel vale por 90 dias. Durante a pausa, o formulário continua gravando na planilha, mas não no banco.

### Limites do plano gratuito

| Limite | Valor | O que acontece ao passar |
|---|---|---|
| Tamanho do banco | 500 MB por projeto | O banco vira somente leitura e para de gravar leads |
| Tráfego de saída | 5 GB por mês (mais 5 GB em cache) | Aviso por e-mail e período de carência |
| Projetos gratuitos | 2 (pausados não contam) | Não dá para criar o terceiro |
| Backup do banco | Sem download | Exportar manualmente (abaixo) |

Consultar o tamanho atual com `select pg_size_pretty(pg_database_size(current_database()));`. Fontes: [cotas e planos](https://supabase.com/docs/guides/platform/billing-on-supabase) · [tamanho do banco](https://supabase.com/docs/guides/platform/database-size).

### Backup

1. A **planilha** é o primeiro backup: o n8n grava nela antes do Supabase.
2. Uma vez por mês, exportar `contatos`, `leads`, `respostas`, `agendamentos` e `vendas` para CSV e guardar fora do Supabase.
3. Antes de qualquer mudança destrutiva, exportar a tabela afetada (seção 8).

### Rotina de conferência

| Frequência | O que conferir |
|---|---|
| Semanal | Execuções com erro dos workflows no n8n; leads novos com `qualidade` diferente de `ok` |
| Mensal | Tamanho do banco; uso de tráfego no painel; exportação dos CSVs; alertas do Security Advisor |
| A cada novo funil | Teste de ponta a ponta com lead de teste e Lighthouse na página |

### Onde olhar

- **n8n:** o histórico de [execuções](https://n8n.srv2164786.hstgr.cloud/home/executions) de cada workflow mostra erro e dados de cada envio.
- **Supabase:** no painel, Logs para erros de API, Advisors para segurança e desempenho, e Usage para os limites acima.

---

## 11. Quando crescer

O modelo de 7 tabelas foi enxugado de propósito; cada tabela cortada pode voltar por migração, sem perder dados, quando o sinal abaixo aparecer.

| Tabela cortada | Sinal de que ela faz falta | Como voltar |
|---|---|---|
| `nichos` | Precisar de dados do nicho (meta, responsável) ou renomear um nicho em um só lugar | Criar `nichos` com os valores distintos de `funis.nicho`, trocar a coluna de texto por `nicho_id` |
| `opcoes` e `opcao_apelidos` | Muitas variações de texto nas respostas, ou querer editar as opções no painel | Criar as duas, preencher a partir de `perguntas.opcoes` e `respostas.valor_padronizado` |
| `estagios` e histórico de estágios | Medir quanto tempo o contato fica em cada estágio, ou ter mais de um pipeline | Criar as duas; a coluna `estagio` atual vira o primeiro registro do histórico |
| `contato_identificadores` | Contatos duplicados por troca de telefone deixarem de ser raros | Criar, copiar o e-mail e o telefone atuais, mover a trava de unicidade para ela |
| `contato_fusoes` | Precisar auditar por que dois contatos foram juntados | Criar; hoje só `fundido_em_id` guarda o destino |
| `entradas_brutas` | Falhas de processamento antes de virar lead ficarem frequentes | Criar e gravar o envio nela antes de processar |

### Quando passar para o plano Pro

O Pro não pausa projetos e amplia as cotas. Considerar migrar quando ocorrer qualquer um destes sinais:

- Passar a rodar tráfego pago relevante e o formulário não puder falhar por banco pausado.
- O banco chegar perto de 400 MB (80% do limite de 500 MB).
- O tráfego de saída mensal se aproximar de 5 GB.
- Precisar de backups com recuperação ou de um banco de cópia para testar mudanças.

O preço e as cotas mudam; conferir em [supabase.com/pricing](https://supabase.com/pricing) antes de decidir.

### Outros clientes

Este banco é só do Eduardo: cada cliente futuro terá banco e infraestrutura próprios. Por isso não há tabela de "conta" nem separação por cliente aqui.

---

## 12. Solução de problemas

Quando algo falha, começar pelo histórico de execuções do workflow no n8n: ele mostra em qual passo parou e com que dados.

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Formulário mostra "Não consegui enviar agora" | Webhook do n8n fora do ar, workflow despublicado ou erro ao gravar na planilha | Abrir as execuções do workflow no n8n, ver o passo com erro e corrigir; a pessoa pode tentar de novo, pois o `event_id` evita duplicar |
| Lead chegou na planilha e não no banco | Projeto pausado, ou erro na função de registro | Conferir o estado do projeto no painel (Resume project se pausado) e reenviar a partir do `payload_bruto` ou da planilha |
| Banco recusa gravações ("read-only transaction") | Banco passou de 500 MB | Reduzir dados ou migrar para o Pro; ver a seção 10 |
| Dois contatos para a mesma pessoa | Telefone novo com e-mail diferente, ou número inválido que não identifica | Juntar pela receita 6.7 e avaliar criar `contato_identificadores` (seção 11) |
| Contato sem telefone ou e-mail válido | O dado veio inválido e foi guardado só como informado no lead | Conferir `telefone_informado` e `email_informado` no lead e corrigir o contato se for o caso |
| Resposta que não casa com nenhuma opção | Texto novo ou variação ainda não mapeada | Ver `valor` x `valor_padronizado`, ajustar a lista `opcoes` da pergunta e reprocessar (6.8) |
| Métricas com spam ou teste | Falta de filtro | Todas as consultas devem filtrar `qualidade = 'ok'` |
| UTMs vazios em leads de anúncio | Link sem parâmetros, ou parâmetros perdidos em redirecionamento | Testar o link do anúncio abrindo-o e conferindo o endereço final |
| Projeto pausou mesmo com o keep-alive | Workflow do keep-alive despublicado, com erro, ou não chegou ao banco | Conferir as execuções do workflow e rodá-lo uma vez manualmente |
| Nota do PageSpeed abaixo de 90 | Script de terceiros ou imagem pesada | Auditar com Lighthouse; ver o `CLAUDE.md` do repositório do site |

---

## 13. Pendências e referências

Antes de criar as tabelas, faltam 5 respostas do Eduardo; as demais decisões têm recomendação e valem se ele não disser o contrário.

### Decisões em aberto

| # | Decisão | Recomendação |
|---|---|---|
| 1 | Tipo do `id`: sequencial ou UUID | Sequencial, com código de prefixo nas visões (`LD-000015`) |
| 2 | Agendamentos: de onde vêm, estados e campos | Estados: agendado, realizado, não compareceu, cancelado |
| 3 | Vendas: campos além de data e valor, e como o Eduardo registra | Produto e observações; registro pela planilha com envio pelo n8n |
| 4 | Estágios do CRM: manter os 8 e quem atualiza | Manter os 8, em coluna de texto no contato |
| 5 | Migração: confirmar os 13 leads reais e o caso "gg" | Migrar os 13; decidir o "gg" |
| 6 | E-mail e telefone apontando para contatos diferentes | Juntar automaticamente, com `fundido_em_id` |
| 7 | Telefone internacional | Aceitar e marcar como suspeito |
| 8 | E-mail com provável erro de digitação | Só marcar, não corrigir |
| 9 | Barreira anti-robô no webhook (Turnstile ou token) | Adicionar antes de divulgar o link em escala |
| 10 | `event_id` do formulário gerado uma vez por sessão | Corrigir: hoje ele muda a cada tentativa de envio |
| 11 | Alerta quando o keep-alive falhar | Mensagem no canal que o Eduardo escolher |

### Pendências de padrão do repositório (apontadas ao colocar este guia aqui)

- [ ] **Nomes no n8n fora do padrão:** os dois workflows foram criados como `Flow \| ESM \| ...`, mas o [`padrao-n8n.md`](padrao-n8n.md) pede `Flow \| <Cliente em PascalCase> \| <Funil> \| <Origem> > <Destino> - <Ação>` (fluxo agendado usa `Agendado` como origem). Falta definir o campo `Cliente` (proposta: `EduardoESM`) e o `Funil`, e renomear.
- [ ] **Payload bruto do formulário não é guardado** antes de gravar na planilha, como pede o `padrao-n8n.md` §2.7 (hoje, com o workflow despublicado ou o n8n fora do ar, o envio se perde). Criar a data table de histórico.
- [ ] **Repositório público:** o `CLAUDE.md` pede manter este repositório privado, porque ele contém IDs de contas e estratégia de verba.

### Ordem sugerida para implementar

1. Responder as decisões 1 a 5.
2. Criar as 7 tabelas, a função de tratamento e de registro, com RLS ligada.
3. Ligar o workflow do formulário ao banco: o n8n grava primeiro na planilha e depois chama a função de registro; falha no Supabase não derruba o formulário.
4. Migrar os leads reais do histórico.
5. Corrigir o `event_id` (decisão 10) e adicionar a barreira anti-robô (decisão 9).
6. Passar a registrar agendamentos e vendas.

### Referências

| Item | Onde |
|---|---|
| Formulário no ar | [metodo-odr.vercel.app/eduardo/diagnostico-medico](https://metodo-odr.vercel.app/eduardo/diagnostico-medico) |
| Código do site | [`metrics-odr/sites`](https://github.com/metrics-odr/sites) (regras de construção no `CLAUDE.md` dele) |
| Hospedagem | Projeto `meus-sites` na Vercel, domínio `metodo-odr.vercel.app` |
| Banco | Supabase, projeto `EduardoSM` (São Paulo), organização `MetricsODR`: [painel](https://supabase.com/dashboard/project/cbriazmvijhbvuxvbhrq) |
| Planilha | [ESM \| Torre de Controle, aba Leads Diagnóstico Médico](https://docs.google.com/spreadsheets/d/1wPGXP5l0SjAon8VQ1vj-778l48zgn9kTAsSBtl1Xhl0/edit#gid=384080503) (27 colunas) |
| Workflow do formulário | [`Flow \| ESM \| Diagnóstico Médico \| Formulário > Sheets - Registra lead do diagnóstico`](https://n8n.srv2164786.hstgr.cloud/workflow/RFRgytKwUZ31zHml) |
| Workflow do keep-alive | [`Flow \| ESM \| Infra \| Agenda > Supabase - Mantém projeto EduardoSM ativo`](https://n8n.srv2164786.hstgr.cloud/workflow/uSpzxE1lp49kL6uO) |
| Arquivo do cliente | [`clientes/eduardoesm.md`](clientes/eduardoesm.md) |
| Padrão de nomes do n8n | [`padrao-n8n.md`](padrao-n8n.md) |
| Pausa de projetos gratuitos | <https://supabase.com/docs/guides/platform/free-project-pausing> |
| Cotas e planos | <https://supabase.com/docs/guides/platform/billing-on-supabase> |
| Tamanho do banco | <https://supabase.com/docs/guides/platform/database-size> |
| Lista de verificação para produção | <https://supabase.com/docs/guides/deployment/going-into-prod> |

Nenhuma chave, senha ou token faz parte deste documento; ficam só nas credenciais do n8n.
