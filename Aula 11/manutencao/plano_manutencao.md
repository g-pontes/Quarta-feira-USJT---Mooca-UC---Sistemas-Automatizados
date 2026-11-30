# Plano de manutenção — célula 11

Política por modo de falha. Os dados que o próprio sistema já gera (contadores, alarmes com hora, tópico
`fabrica/celula11/manutencao`) alimentam as decisões preditivas.

| Ativo | Modo de falha | Política | Evidência / gatilho |
|---|---|---|---|
| M1 (motor da esteira) | rolamento, sobrecarga | preditiva + preventiva | corrente e vibração; inspeção a cada N peças (`C_PROD`) |
| Cilindro A1 | vazamento, atrito, perda de pressão | preditiva pelo tempo de curso | tendência do tempo de avanço e retorno (`cycleTime`); timeouts (`C_TIMEOUT`, `ALM_A_TIMEOUT`, `ALM_R_TIMEOUT`) |
| B1, B2, B3 | desalinhamento, cabo, sujeira | preventiva + teste funcional | falha de sensor (`ALM_SENSOR`), timeouts; teste de E/S do comissionamento |
| Válvulas Y1/Y2 | bobina queimada, carretel travado | preventiva + corretiva planejada | timeouts repetidos com o comando ativo; resistência da bobina |
| E0, G1, STOP | contato colado, cabo | preventiva (teste periódico obrigatório) | teste de emergência e da proteção (T03) a cada turno/semana |
| HMI e rede | perda de comunicação, dado congelado | monitoramento + corretiva | `ALM_COM` com hora; qualidade e timestamp no supervisório |

**Indicadores.** MTBF e MTTR por ativo (a partir dos alarmes com hora), disponibilidade, contagem de timeouts por
mil peças, backlog e recorrência. Um timeout que se repete no mesmo ativo dispara análise de causa (não basta resetar).

**Registro de intervenção.** Data/hora, modo, etapa, alarmes ativos, estados de E/S, causa encontrada, ação, teste de
retorno (caso de `../testes.csv` repetido) e versão do programa.
