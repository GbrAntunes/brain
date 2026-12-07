Extensão do [[Teorema CAP]] para [[Sistemas distribuídos]]. O CAP foca em como um sistema de dados distribuídos responde em casos de falhas como um problema de conexão, interferências, etc. O PACELC analisa também o caminho feliz: caso tudo esteja bem, como a base de dados vai se comportar? Qual sua prioridade?

Então em caso de partição entre os nós, o PACELC te dá a mesma resposta que o CAP daria. Caso não haja partição, o PACELC lhe informa como a base de dados opera.

Para além do CAP já discutido, o PACELC adiciona dois novos integrantes:
### Else (E)
O sistema opera sem falhas de rede
### Latency (L)
O sistema prioriza respostas rápidas

### Como ler as siglas

![[Pasted image 20260810171456.png]]

Um sistema sendo representado pelo PACELC será sempre a combinação entre duas siglas. Sempre teremos `P`, seguido por algumas das capacidades do CAP, depois um `/E` indicando que a próxima letra indica o caminho feliz.
A letra do E depende da configuração, não do produto: EC é replicação síncrona (o `COMMIT` só responde ok depois do ack das réplicas), EL é assíncrona (responde sem esperar a réplica). Em bancos *leaderless*, quem faz esse papel é o [[Quórum]].
### Exemplos práticos
- PA/EL - Se houver partição, prioriza availability. Caso não haja partição, prioriza latência. Um exemplo é o Amazon DynamoDB, tolerante quando tem algum problema de partição e rápido quando está tudo certo.
- PC/EC - Se houver partição ou não, prioriza consistência. Sistemas bancários são bons exemplos, como o CockroachDB.
- Postgres: por padrão é **EL**. Tem líder único e o primário não sabe das réplicas, então o `COMMIT` responde sem esperar nenhuma. Chegar a EC é configuração (ver [[Postgresql]]).

### O que o EL perde
- **Leitura desatualizada:** o `COMMIT` não espera a réplica receber o WAL, então quem lê da réplica logo depois de escrever não vê a própria escrita. Ex.: o cliente finaliza a compra, não vê o pedido em "Meus pedidos" e compra de novo.
- **Commit confirmado que some:** enquanto só o primário tem a escrita, se ele morre e a réplica é promovida, um commit que o cliente já recebeu como ok deixa de existir. É pior que o atraso: recarregar não resolve, e o que aconteceu fora do banco (a cobrança no gateway) continua de pé.

Saída intermediária para a primeira perda: *read-your-writes*. Quem acabou de escrever lê do primário por alguns segundos, e o resto segue na réplica. Não resolve a segunda; para essa, só o síncrono, com o custo de cada `COMMIT` esperar a réplica.
