### Conceito
A idempotência é a propriedade de uma operação que pode ser aplicada várias vezes sem alterar o resultado final após a primeira execução.

### Exemplo
Chamar um elevador 1 vez ou 35 vezes não altera a ação do elevador. Ele vai responder ao primeiro chamado e todos os próximos ele vai ignorar até que ele conclua a ação do primeiro clique do botão.

### De onde vem a duplicata
O clique duplo do usuário é o caso anedótico. O caso estrutural é outro:

- **Retry sobre timeout**: o cliente envia, o servidor processa, a resposta se perde na volta. O cliente não tem como distinguir "não processou" de "processou e eu não soube" — então ele tenta de novo, e está certo em tentar.
- **Filas *at-least-once*** (SQS, Kafka, RabbitMQ): a entrega duplicada é garantia do broker, não bug. O único sinal que o broker recebe do consumer é o ack (no SQS, o `DeleteMessage`); sem ele, "não processou" e "processou e caiu antes de confirmar" são indistinguíveis, e nenhuma regra acerta os dois:

| regra do broker | não processou | processou, sem ack |
| --------------- | ------------- | ------------------ |
| reentrega (*at-least-once*) | ✅ | ❌ duplica |
| não reentrega (*at-most-once*) | ❌ perde | ✅ |

*Exactly-once*, na prática, é *at-least-once* + idempotência no consumidor; trocar de broker não resolve. A marca de "processado" vai na mesma transação do efeito ([[Transaction]]).

Ou seja: a duplicata é inevitável em sistema distribuído. Idempotência é o que torna ela inofensiva.

### No HTTP: contrato não é garantia
A spec do HTTP define `PUT` e `DELETE` como idempotentes; `POST` e `PATCH` não são obrigados a ser. Mas o método é um contrato, não uma garantia: quem cumpre é a implementação. O que decide é se a operação é **absoluta** (descreve o estado final) ou **relativa** (aplica sobre o estado atual):

| requisição (saldo inicial 1000) | depois de 2 execuções |
| ------------------------------- | --------------------- |
| `PATCH /accounts/42 { "balance": 900 }` | 900 — absoluta, segura |
| `PUT /accounts/42 { "balance_delta": -100 }` | 800 — relativa, quebra o contrato do `PUT` |

Quando possível, use valor absoluto. Quando a operação é relativa por natureza (`POST /orders` cria um pedido a cada chamada), quem protege é a chave de idempotência abaixo.

### Implementação
Atribua uma chave à requisição via header, algo como `X-Idempotency-Key: '8712318371623'`, gerada pelo **cliente** (o servidor não sabe que duas requisições são a mesma).

#### 1. A resposta é reproduzida, não ignorada
O erro comum é "processa a primeira e ignora o resto". Se a duplicata veio de um retry por timeout, o cliente **ainda não tem a resposta** — ignorar deixa ele no escuro pra sempre.

O correto: guardar a resposta da primeira execução junto com a chave e **reproduzi-la** na duplicata. Mesma requisição → mesma resposta, mesmo status.

#### 2. A chave precisa de estado, não só de existência
Registrar a chave só no fim não resolve: duas requisições concorrentes passam pela verificação antes de qualquer uma terminar. Grave o registro **na chegada**, com estado:

| estado | significado | resposta à duplicata |
| ------ | ----------- | -------------------- |
| `in_progress` | primeira ainda executando | `409 Conflict` — tente de novo depois |
| `completed` | terminou | resposta guardada, replay |

```SQL
CREATE TABLE idempotency_keys (
  key         TEXT PRIMARY KEY,   -- UNIQUE é o que resolve a corrida
  status      TEXT NOT NULL,
  response    JSONB,
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);
```

**O `UNIQUE` do banco é quem decide o vencedor**, não a aplicação. `SELECT` + `INSERT` é uma janela de corrida: entre um e outro, a outra requisição também não encontrou nada e também vai inserir. Faça o `INSERT` direto e trate a violação de constraint como "já existe".

#### 3. `in_progress` precisa de prazo
Se o processo morre entre gravar `in_progress` e `completed`, todo retry recebe `409` para sempre e o cliente nunca sabe se pagou. Sem informação de tempo, a linha de uma execução viva e a de uma morta são idênticas.

A saída é um prazo (*lease*): o retry que encontra `in_progress` com `updated_at` mais antigo que o prazo assume a chave e reexecuta.
- **O prazo é maior que a duração máxima legítima** (ex.: timeout do gateway + folga). Curto demais, o retry assume uma execução viva e duplica.
- **Assumir a chave também é corrida**, e quem decide é a gravação, como no `UNIQUE`:
  ```sql
  UPDATE idempotency_keys SET updated_at = now()
  WHERE key = $1 AND status = 'in_progress'
    AND updated_at < now() - interval '5 minutes';
  ```
  Só quem afeta 1 linha reexecuta.
- **O prazo não diz onde a primeira parou** (o gateway pode ter cobrado): antes de reexecutar, reconcilie com o gateway, ou repasse a mesma chave de idempotência para ele.

### Conceitos relacionados
[[Transaction]], [[Sistemas distribuídos]]