A pasta **Inbox** serve para notas rápidas sobre o que precisa ser feito

---
# Melhorias

- [x] [[Níveis de isolamento]] — nomear *dirty read* como a única garantia do `READ COMMITTED`
- [ ] [[Níveis de isolamento]] — incluir `REPEATABLE READ`; a nota promete "níveis" mas só mostra dois
- [x] [[Níveis de isolamento]] — ligar o retry do `SERIALIZABLE` a [[Idempotência]]
- [x] [[Níveis de isolamento]] — exemplo de *write skew* (regra sobre várias linhas, ex.: plantão mínimo) e por que `FOR UPDATE` na própria linha e o guard no `WHERE` não cobrem esse caso
- [x] [[Níveis de isolamento]] — custos do `SERIALIZABLE` além do retry: abortos sob disputa (trabalho refeito) e por que não usá-lo como padrão
- [x] [[WAL]] — explicar o checkpoint: como o recovery sabe de onde reaplicar
- [x] [[WAL]] — replicação síncrona vs assíncrona (commit esperando o ack da réplica) e link pra [[Teorema PACELC]]
- [x] [[WAL]] — o custo do `fsync`: latência por commit, e por que o buffer do SO retorna sucesso antes da mídia
- [ ] [[lost update]] — completar "sistema de versões": o `UPDATE` com a versão no `WHERE`, a checagem de rowcount e o retry relendo
- [ ] [[lost update]] — no lock pessimista, dizer o que B lê quando a trava é liberada e que `FOR UPDATE` não bloqueia `SELECT` comum
- [ ] [[lost update]] — critério de escolha entre as três: quando o cálculo cabe no SQL, quando há chamada externa, frequência de conflito
- [x] [[Índice composto]] — deixar claro que a ordem que importa é a da definição do índice, não a do `WHERE`
- [ ] [[Índice composto]] — critério pra escolher a ordem das colunas (consultas a atender + seletividade da 1ª coluna), com link pra [[Índices]]
- [ ] [[Índice composto]] — a nota cita "ordenação" sem mecanismo: quando o índice já entrega na ordem do `ORDER BY` e o `Sort` some do plano (inclusive quando ele não ajuda o filtro)
- [ ] [[Índice composto]] — composto × dois índices separados: o que o `BitmapAnd` lê a mais, e por que o composto torna redundante o índice simples na 1ª coluna
- [ ] [[Quórum]] — a leitura volta com `R` respostas que podem divergir; é a versão/timestamp que escolhe a atual (mesmo mecanismo da coluna `version` de [[lost update]])
- [x] [[Quórum]] — critério pra desbalancear `R` e `W` (número pequeno pra operação frequente) e o custo de `W = N`: escrita para se uma réplica cai, latência refém da mais lenta — linkar [[Teorema PACELC]]
- [ ] [[Cluster]] — expandir além da definição: o que as réplicas resolvem, como decidem quem responde, e linkar [[Quórum]] e [[Sistemas distribuídos]]
- [ ] [[EXPLAIN ANALYZE]] — incluir `Rows Removed by Filter`: é ele que diz se vale índice (ler 1 mi e devolver 3 vs devolver 400 mil), linkando a seletividade de [[Índices]]
- [ ] [[EXPLAIN ANALYZE]] — separar `ANALYZE` (comando que recoleta estatísticas) de `EXPLAIN ANALYZE`; estatística velha é a causa usual de estimado ≠ real. Citar `BEGIN; ... ROLLBACK;` como forma de medir DML sem persistir ([[Transaction]])
- [x] [[Testes de software]] — preencher "Pirâmide de teste" e "Cobertura" (hoje só títulos): proporção entre os níveis e o que a cobertura mede/não garante
- [ ] [[teste de unidade]] — como testar unidade que depende de banco/HTTP: stub via injeção de dependência, e a alternativa melhor (extrair a regra pura, I/O na borda). Distinguir stub/mock/fake/spy
- [ ] criar nota [[Partição de equivalência]] (ou seção em teste caixa preta) — critério de parada: classe de equivalência + análise de valor limite, e por que testar `0.1` e `0.37` não acrescenta nada
- [ ] [[Postgresql]] — ligar "objeto-relacional" e "estende o SQL" às features que a nota já cita (tipos e funções próprios, outras linguagens), com exemplos concretos (`CREATE TYPE`, `CREATE FUNCTION`, `ON CONFLICT`)
- [x] [[Postgresql]] — dizer o que se customiza no [[Teorema PACELC]]: replicação síncrona × assíncrona, e o que cada uma custa
- [ ] [[Índices]] — explicar por que FK precisa de índice próprio se a PK do outro lado já tem: direção do JOIN e lookup repetido uma vez por linha do outro lado (Nested Loop)
- [ ] [[Índices]] — dizer por que o índice perde em predicado pouco seletivo (ponteiro até a tabela = acesso aleatório × Seq Scan sequencial) e que seletividade é do valor filtrado, não só da coluna
- [x] [[Teorema PACELC]] — o exemplo "Postgres = PC/EC" contradiz a regra de que a sigla é da configuração: dizer qual é o padrão de replicação do Postgres e o que se configura pra chegar em EC
- [x] [[Teorema PACELC]] — o EL hoje só aparece como "mais rápido": falta o que se perde (leitura atrasada na réplica e commit confirmado que some no failover) e a saída intermediária *read-your-writes*
- [ ] [[Teorema CAP]] — explicar quem continua atendendo numa partição CP (o lado com maioria) e por que clusters usam número ímpar de nós, linkando [[Quórum]]
- [ ] [[Transaction]] — a regra "chamada externa fora do `BEGIN`" não mostra a forma: como quebrar o fluxo em transações curtas em volta da chamada, e o que acontece se o processo cair entre elas
- [ ] [[Transaction]] — Consistência diz só "estado válido": falta quem define o que é válido e quem garante (o banco ou a aplicação)
- [x] [[Transaction]] — o bloco de exemplo tem `BEGIN` aninhado e `COMMIT` depois do `ROLLBACK`; separar em dois exemplos que façam sentido sozinhos
- [x] [[Tipos comuns de vulnerabilidade]] — sequestro de sessão: faltam as defesas da aplicação (flags do cookie `HttpOnly`/`Secure`, fechar o XSS) e o 2FA aparece como defesa, mas não protege sessão já roubada
- [x] [[Tipos comuns de vulnerabilidade]] — CSRF: explicar por que o atacante não tem acesso ao token (o navegador anexa o cookie sozinho; o token precisa ser lido, e a Same-Origin Policy impede)
- [x] [[Tipos comuns de vulnerabilidade]] — BAC: nomear *mass assignment* (`req.body` direto no update) e a correção por allowlist de campos
- [x] [[Idempotência]] — filas *at-least-once*: dizer por que o broker não consegue garantir entrega única (sem ack, não distingue "não processou" de "processou e não confirmou")
- [x] [[Idempotência]] — o que fazer com um `in_progress` órfão, quando o processo cai no meio da execução e a chave fica travada
- [x] [[Idempotência]] — camada HTTP: quais métodos são idempotentes por definição (`PUT`/`DELETE` × `POST`) e operação absoluta × relativa
- [x] criar nota [[MCP - Segurança]] (estudo guiado) — prompt injection via resultado de ferramenta, "tríade letal" (dado privado + conteúdo não confiável + canal de saída), tool poisoning, OAuth nos servidores remotos
- [ ] criar nota [[MCP - OAuth]] (estudo guiado) — quem é o dono do token em servidor remoto, *confused deputy*, por que o servidor não pode repassar o token do usuário (token passthrough), escopo por usuário via SSO
- [ ] [[Quórum]] — "garante consistência" sem o mecanismo: sobreposição obrigatória entre o conjunto escrito e o lido, e por que `R + W = N` não basta (conjuntos disjuntos)
- [x] [[Quórum]] — no Quorum Commit do Postgres, dizer o que o `ANY k` garante (commit sobrevive ao failover) e o que não garante (leitura em réplica fora do `k` volta desatualizada)
- [ ] [[Testes de software]] — pirâmide: além do custo de manutenção, os motivos de poucos E2E — feedback lento, teste instável (*flaky*) por depender do ambiente inteiro, e falha que não aponta onde está o problema
- [ ] [[Testes de software]] — test double: dizer qual nível pega a quebra de contrato que o double esconde (integração com o repositório real) e preencher [[teste de integração]], hoje vazia
- [ ] [[Testes de software]] — "automatizados são mais caros" sem o trade-off: caro pra escrever, quase grátis por execução — é isso que justifica automatizar a regressão
# Sugestões de estudo
---
- [ ] Design Patterns
- [ ] Padrão SAGA
- [x] [[B-tree]] — o caminho da busca pontual: comparação no nó, descida por um ponteiro, custo logarítmico (árvore rasa e larga) e o salto final da folha pra linha na tabela
- [x] [[B-tree]] — por que valores só nas folhas favorece range: descida única até o início + caminhada lateral nas folhas encadeadas, sem voltar pra raiz
- [ ] [[B-tree]] — o que acontece numa escrita: inserção localizada na folha e split que pode propagar pra cima (não é "remontar a árvore")
- [x] [[WAL]] — deixar explícito que o log guarda o efeito resolvido (página/valor), não o comando SQL, e por que isso torna o redo seguro
- [ ] criar nota [[Connection pooling - Pooler externo]] — PgBouncer/Supavisor, modos sessão × transação e o que deixa de funcionar no modo transação
- [ ] [[lost update]] — update atômico: dizer que a transação concorrente espera a trava e relê o valor commitado (no exemplo, o final é 1300)
- [ ] [[Problema n+1]] — trocar "problema de algoritmo" pelo mecanismo do custo: um round trip por query (RTT × n), e por que índice não resolve
- [ ] [[Problema n+1]] — batching com limite por grupo (últimos 5 posts por usuário): `LIMIT` é global; dizer que são 2 consultas agrupadas em memória
- [x] [[Problema n+1]] — corrigir a conta da home (4,5 mi → 7,65 mi) e mostrar o número com batching
- [ ] [[EXPLAIN ANALYZE]] — mover `cost`/`rows` estimados para a seção do `EXPLAIN` e mostrar como comparar estimado × real
- [ ] [[EXPLAIN ANALYZE]] — em "Utilidade", incluir a conta frequência × tempo e as razões do índice ignorado (função na coluna, índice de expressão, baixa seletividade)

# Trilha: da máquina pra produção (GCP)
---
Decidido em 2026-11-16. A dor começa quando a aplicação sai do PC: hoje o Cloud Build faz deploy direto a cada push na `main`, sem CI antes e sem homologação, e dev (SQLite) é diferente de prod (Postgres/Supabase). Estudar nesta ordem, porque os ambientes afetam log e build. Caso real pra ancorar as notas: social-one-api (Nest + Cloud Run + Supabase + Clerk + GCS).

Nas notas desta trilha, incluir a seção **Quando usar / quando não usar / sinais de que deu errado**.

**1. Ambientes**
- [x] criar nota [[Paridade entre ambientes]] — fator X do 12-factor; o que se perde com SQLite em dev e Postgres em prod (isolamento, `FOR UPDATE`, planos de query) e como ter Postgres local
- [x] criar nota [[Dados de homologação]] — seed, reset completo e de onde vêm os dados (saiu do estudo de paridade)
- [x] criar nota [[Ambiente local com múltiplos repositórios]] — onde mora o compose com API e front em repos separados (saiu do estudo de paridade)
- [x] criar nota [[Configuração por ambiente]] — build once, deploy many: uma imagem promovida entre os ambientes, com config injetada; `NODE_ENV` (modo de build) × ambiente de execução; Secret Manager
- [ ] criar nota [[Isolamento de ambientes no GCP]] — projeto e service account por ambiente, IAM com mínimo privilégio, instâncias separadas de serviços de terceiros (Supabase, Clerk)
- [ ] criar nota [[Infraestrutura como código]] — como IaC garante que homologação e prod tenham a mesma infra (mesmo código, variáveis diferentes); Terraform/OpenTofu e estado num bucket do GCS; de onde vem o custo real (curva de aprendizado, não licença)
- [ ] criar nota [[Promoção e rollback no Cloud Run]] — tag de imagem por commit SHA no Artifact Registry, revisões, traffic split e como voltar uma versão

**2. CI/CD**
- [ ] criar nota [[CI como gate de deploy]] — o que deve barrar um deploy (lint, typecheck, testes) e onde isso roda no fluxo atual com Cloud Build
- [ ] criar nota [[Mudança compatível de API]] — expand/contract: o novo convive com o antigo no intervalo entre o deploy da API e o do front; mesmo raciocínio de migration sem downtime
- [ ] criar nota [[Fluxo de deploy com homologação]] — branch/tag → homologação → prod; quem aprova a promoção e o que é testado em cada etapa

**3. Logs**
- [ ] criar nota [[Log estruturado]] — JSON no stdout, o que o Cloud Logging interpreta sozinho no Cloud Run (`severity`), níveis de log com critério
- [ ] criar nota [[Correlação de requests]] — trace id por request (`X-Cloud-Trace-Context`): como ligar todas as linhas de uma requisição
- [ ] criar nota [[De log a alerta]] — Error Reporting, métricas baseadas em log, alertas; depois [[SLI SLO e error budget]]

**4. Build**
- [ ] criar nota [[Cache de camadas no Docker]] — por que a ordem das instruções importa, build context e `.dockerignore`, multi-stage (no social-one-api, `npm ci` roda duas vezes e `.git`/`test`/`.sqlite` entram no contexto)
- [ ] criar nota [[Cache no CI]] — reaproveitar dependências e camadas entre builds no Cloud Build
- [ ] criar nota [[Build do frontend]] — bundling × typecheck: o que cada um custa e como medir qual etapa pesa; config em runtime (as `VITE_*` são embutidas no bundle e quebram o "build once" de [[Configuração por ambiente]])
- Princípio da trilha: **medir antes de otimizar**, o mesmo raciocínio do [[EXPLAIN ANALYZE]]
- [x] [[Postgresql]] — dizer que o padrão é replicação assíncrona (EL sem configurar nada) e corrigir o link `[[MVVC]]` → MVCC
- [ ] [[MCP - Model Context Protocol]] — primitivas: exemplo de fronteira tool × resource (dado com argumento descoberto no meio da tarefa → tool; contexto fixo como o schema → resource)
- [ ] [[MCP - Model Context Protocol]] — transporte: desligamento de alguém (stdio = token espalhado em N máquinas, revogar um a um; HTTP + OAuth via SSO = conta desativada corta o acesso) e o que o log do Jira mostra no stdio (dono do token, não se foi humano ou agente)
- [x] [[B-tree]] — o `ORDER BY` sai de graça: a caminhada nas folhas já entrega na ordem, então o `Sort` some do plano (hash: `Seq Scan` + `Filter` + `Sort`)
- [x] [[teste de unidade]] — relógio (`new Date()`) também é dependência externa: o que muda na regra pra que o teste de "expirado" não quebre sozinho com o tempo
- [ ] [[Configuração por ambiente]] — rotação de segredo: em que ordem criar a versão nova, subir revisão nova e revogar a antiga, e o que quebra se revogar antes
- [x] [[MCP - Segurança]] — o exemplo da CTE com `DELETE` está ligado à regex errada: ele fura "começa com `SELECT`", não um bloqueio de `DELETE`
- [ ] [[Dados de homologação]] — anonimização: por que trocar nome, e-mail e CPF não basta se os `id` continuam os mesmos de prod
- [ ] [[Dados de homologação]] — resetar por dump × por seed: o que se perde com o dump conforme o schema muda
- [ ] [[Ambiente local com múltiplos repositórios]] — com cliente mobile, o intervalo entre versões não é de minutos: o que muda em quanto tempo o campo antigo precisa conviver (app velho segue instalado)
- [ ] [[Índices]] — corrigir "`BETWEEN` ignora o índice": intervalo é o forte da B-tree; o que decide é a seletividade do intervalo (3 dias × 2 anos), e mencionar data guardada como `text` (ordem de texto quebra o resultado)
- [ ] escrever nota [[SGBD]] — hoje rasa demais pra revisão; o que um SGBD faz além de guardar dados, ligando com [[Transaction]] e [[Índices]]
- [ ] escrever nota [[Sistemas distribuídos]] — hoje rasa demais pra revisão; por que distribuir e o que se perde, servindo de hub pra [[Teorema CAP]], [[Teorema PACELC]] e [[Quórum]]
- [ ] escrever nota [[Security Headers]] — hoje só o título; CSP (`script-src`, `connect-src`) como segunda camada contra XSS, e os demais headers comuns
- [ ] escrever nota [[teste caixa preta]] — hoje rasa demais pra revisão; o que é, contraste com caixa branca e quando usar
- [ ] [[Níveis de isolamento]] — regra que depende de uma linha que ainda vai ser inserida (ex.: máximo de reservas por sala): o que o `FOR UPDATE` trava e por que isso não cobre o `INSERT`
- [ ] [[Níveis de isolamento]] — o exemplo do `READ COMMITTED` está rotulado "read skew / lost update", mas é *lost update*; separar os dois ou tirar o *read skew*
