[[SGBD]] objeto-relacional de código aberto que estende a linguagem [[SQL]].
### Por que usar Postgres
- Extremamente extensível, permitindo criar seus próprios tipos de dados, criar funções personalizadas e até usar diferentes linguagens de programação.
- Versátil. No [[Teorema PACELC]], o que se customiza é a replicação. O padrão é assíncrono (EL): o primário não sabe das réplicas e o `COMMIT` responde sem esperar nenhuma. Para EC, declara-se no primário quais réplicas são síncronas (`synchronous_standby_names`), e o `COMMIT` passa a esperar o ack delas (`synchronous_commit`). O custo: o RTT até a réplica em todo commit (~120 ms com primário em SP e réplica em Virginia, contra ~2 ms) e, se a única réplica síncrona cai, as escritas param.

### Conceitos
[[MVCC]]
[[Connection Pool]]
[[Índices]]
[[Transaction]]