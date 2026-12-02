O "I" do ACID em [[Transaction]] não é ligado/desligado: é um botão com níveis, e o default do Postgres (`READ COMMITTED`) é o mais fraco deles.

### O que o READ COMMITTED garante (e o que não garante)
Ele garante apenas que você não lê dado não commitado por outra transação, ou seja, impede o *dirty read*. **Não garante** que o dado que você leu continue válido até o `COMMIT`.

O caso clássico:

```SQL
BEGIN;
	SELECT balance FROM accounts WHERE id = 1;   -- lê 100
	-- outra transação debita 80 e commita aqui
	UPDATE accounts SET balance = 20 WHERE id = 1; -- decidiu com saldo velho
COMMIT;
```

Estar dentro de uma transação não impediu a decisão sobre um dado desatualizado. Isso é *read skew* / *[[lost update]]*.

### As saídas
- **`SELECT ... FOR UPDATE`**: trava as linhas lidas até o fim da transação. Quem tentar ler com `FOR UPDATE` espera. É o mais comum e o mais barato.
- **`SERIALIZABLE`**: o banco garante que o resultado é equivalente a alguma execução sequencial das transações. Cobre tudo, mas aborta transações com erro de serialização — a aplicação **precisa** tratar e tentar de novo. O retry refaz tudo desde o `BEGIN`, inclusive as leituras. O abort desfaz só o que está no banco, não alertas disparados nem chamadas a gateway. Por isso o bloco retentado precisa ser [[Idempotência|idempotente]]: o efeito externo vai para depois do `COMMIT`, ou é identificado por uma chave, para que a repetição seja tratada como a mesma requisição.
- **Guarda no `WHERE`**: em vez de ler-decidir-escrever, escreva a condição na própria escrita e verifique quantas linhas foram afetadas.
  ```SQL
  UPDATE accounts SET balance = balance - 80
  WHERE id = 1 AND balance >= 80;
  ```
  Se afetou 0 linhas, não tinha saldo. Uma operação atômica, sem lock explícito.

### Quando a regra envolve várias linhas: *write skew*
Regra: no mínimo 1 médico de plantão por turno. Alice e Bob estão de plantão e pedem folga ao mesmo tempo. Cada transação conta quantos estão de plantão (vê 2) e tira só a própria linha.

| | Alice | Bob |
| --- | --- | --- |
| escreve e trava | linha da Alice | linha do Bob |
| lê para decidir | as duas | as duas |

Cada transação trava a linha que escreve, mas depende da linha que a outra está escrevendo, e a lê sem trava. Ninguém espera, as duas decidem com "2" e o turno fica com zero. Por isso nem o `FOR UPDATE` na própria linha nem o guard no `WHERE` (com o `count` numa subquery) protegem esse tipo de regra: travamos uma linha, mas a regra depende de um conjunto.

### Como ponderar
Comece pelo guard no `WHERE` quando a regra couber numa condição. Use `FOR UPDATE` quando precisar ler, calcular fora do banco e depois escrever. Deixe `SERIALIZABLE` para os poucos fluxos em que a invariante envolve várias linhas ou tabelas. Ele não trava: deixa todas rodarem e aborta as que conflitam, em geral no `COMMIT`. Sob disputa (200 inscrições para 10 vagas), a maioria aborta depois de fazer o trabalho inteiro, tenta de novo e colide de novo: trabalho refeito, latência e erro para o usuário com vaga sobrando. Como padrão do banco inteiro, ele trata com o máximo rigor até a troca de um nome. Todo caminho de código passa a precisar de retry idempotente e a pagar esse custo, sem ganhar nada.

Conceitos relacionados: [[Transaction]], [[Postgresql]]
