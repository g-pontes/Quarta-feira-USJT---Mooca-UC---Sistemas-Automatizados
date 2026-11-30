# Célula de separação e transferência — relatório de testes

Gerado por `simulacao/verifica.py` em 2026-11-30T01:50:38Z a partir da execução no motor nativo do PLC Simulator Online (`index-CrY_-lty.js`, 2026-11-29T23:35:50.466Z). O esperado de cada caso foi fixado antes da execução, a partir das regras do motor e da política do tema (README, seção Validação). Tempo do simulador: 66 ms por varredura.

## Resumo

| Item | Resultado |
|---|---|
| Programa C — célula de separação e transferência (núcleo integrado) | 66/66 casos, 270 varreduras |
| Nativo × interpretador independente | 3510/3510 registros de varredura idênticos (cada um com todas as tags observadas; programa e mutantes) |
| Invariantes | 8/8 sem violação (270 varreduras) |
| Mutantes | 12/12 reprovados onde devem |
| Capturas | 11/11 conferidas (2026-11-29T23:36:24.700Z) |

## Programa C — célula de separação e transferência (núcleo integrado)

### SEQ-NOMINAL — ciclo nominal: start, transporte, avanço, retorno, novo transporte

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T01 | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1, START_P=1, SAFE=1, ALM_SAFE=0, ALM_SENSOR=0, ALM_A_TIMEOUT=0, ALM_R_TIMEOUT=0, ALM_COM=0 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1, START_P=1, SAFE=1, ALM_SAFE=0, ALM_SENSOR=0, ALM_A_TIMEOUT=0, ALM_R_TIMEOUT=0, ALM_COM=0 | PASSA |
| T01b | START=0 | 5 | em todas as 5 varreduras: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, START_P=0 | em todas as 5 varreduras: confere | PASSA |
| T02 | B1=1 | 1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TR12=1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TR12=1 | PASSA |
| T07a | B3=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=1, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=0, Y2=1, TR23=1 | fim: STEP_T=0, STEP_A=0, STEP_R=1, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=0, Y2=1, TR23=1 | PASSA |
| T07b | B2=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR31=1, C_PROD.CV=1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR31=1, C_PROD.CV=1 | PASSA |
| T07c | — | 3 | em todas as 3 varreduras: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, C_PROD.CV=1, TR31=0 | em todas as 3 varreduras: confere | PASSA |

### SEQ-B1-PRESO — peça não sai de B1: novo avanço logo depois do retorno (P4)

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T07d | — | 1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TR12=1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TR12=1 | PASSA |

### SEQ-G1 — G1 abre durante o avanço; rearme com reset, recolhimento manual e novo start

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T03 | G1_OK=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, SAFE=0, ALM_SAFE=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, SAFE=0, ALM_SAFE=1 | PASSA |
| T03b | G1_OK=1 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, SAFE=1, ALM_SAFE=1 | em todas as 3 varreduras: confere | PASSA |
| T05a | START=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1 | PASSA |
| T05b | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SAFE=0, RST_OK=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SAFE=0, RST_OK=1 | PASSA |
| T05c | HMI_RESET=0 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SAFE=0 | em todas as 2 varreduras: confere | PASSA |
| T05d | START=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T05e | HMI_JOG_RET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1, MAN_ARM=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1, MAN_ARM=1 | PASSA |
| T05f | B2=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T05g | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1 | PASSA |

### SEQ-TIMEOUT-A — B3 não chega: timeout de avanço na 46ª varredura com TON_A habilitado

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T04a | B1=0, B2=0 | 45 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TON_A.ET=2970, TON_A.Q=0; em todas as 45 varreduras: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, ALM_A_TIMEOUT=0 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, TON_A.ET=2970, TON_A.Q=0; em todas as 45 varreduras: confere | PASSA |
| T04b | — | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, TON_A.Q=1, TON_A.ET=3000, ALM_A_TIMEOUT=1, C_TIMEOUT.CV=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, TON_A.Q=1, TON_A.ET=3000, ALM_A_TIMEOUT=1, C_TIMEOUT.CV=1 | PASSA |
| T04c | — | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, TON_A.ET=0, ALM_A_TIMEOUT=1, C_TIMEOUT.CV=1 | em todas as 3 varreduras: confere | PASSA |
| T05h | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_A_TIMEOUT=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_A_TIMEOUT=0 | PASSA |
| T05i | HMI_RESET=0 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_A_TIMEOUT=0, TON_A.Q=0 | em todas as 3 varreduras: confere | PASSA |

### SEQ-TIMEOUT-R — B2 não volta: timeout de retorno

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T09a | B3=0 | 45 | fim: STEP_T=0, STEP_A=0, STEP_R=1, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=0, Y2=1, TON_R.ET=2970, TON_R.Q=0; em todas as 45 varreduras: STEP_T=0, STEP_A=0, STEP_R=1, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=0, Y2=1, ALM_R_TIMEOUT=0 | fim: STEP_T=0, STEP_A=0, STEP_R=1, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=0, Y2=1, TON_R.ET=2970, TON_R.Q=0; em todas as 45 varreduras: confere | PASSA |
| T09b | — | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, TON_R.Q=1, ALM_R_TIMEOUT=1, C_TIMEOUT.CV=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, TON_R.Q=1, ALM_R_TIMEOUT=1, C_TIMEOUT.CV=1 | PASSA |

### SEQ-SENSOR — B2 e B3 ativos juntos: falha de sensor

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T10a | B3=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SENSOR=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SENSOR=1 | PASSA |
| T10b | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SENSOR=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SENSOR=1 | PASSA |
| T10c | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SENSOR=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SENSOR=0 | PASSA |

### SEQ-HMI — perda da HMI em automático: o controle local continua

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T06a | HMI_OK=0 | 3 | em todas as 3 varreduras: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, ALM_COM=1 | em todas as 3 varreduras: confere | PASSA |
| T06b | B1=1 | 1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, ALM_COM=1 | fim: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, ALM_COM=1 | PASSA |
| T06c | HMI_RESET=1, B1=0, B2=0 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=1, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=0, Y1=1, Y2=0, RST_OK=0, ALM_COM=1 | em todas as 2 varreduras: confere | PASSA |
| T06d | STOP_OK=0, HMI_RESET=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_COM=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_COM=1 | PASSA |
| T06e | HMI_OK=1, STOP_OK=1 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_COM=0 | em todas as 2 varreduras: confere | PASSA |

### SEQ-MANUAL — manual: comandos individuais com limites, intertravamento, STOP, perda da HMI e G1

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T08a | HMI_JOG_AV=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=1, Y2=0, MAN_ARM=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=1, Y2=0, MAN_ARM=1 | PASSA |
| T08b | B3=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T08c | HMI_JOG_RET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T08d | HMI_JOG_AV=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1 | PASSA |
| T08e | STOP_OK=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0 | PASSA |
| T08f | STOP_OK=1 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0 | em todas as 2 varreduras: confere | PASSA |
| T08g | HMI_JOG_RET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=1 | PASSA |
| T08h | HMI_OK=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0, ALM_COM=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0, ALM_COM=1 | PASSA |
| T08i | HMI_OK=1 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, MAN_ARM=0 | em todas as 2 varreduras: confere | PASSA |
| T08j | B2=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T08k | HMI_JOG_M1=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=1, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=1, Y1=0, Y2=0 | PASSA |
| T08l | B2=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T08m | G1_OK=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1, MAN_ARM=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1, MAN_ARM=0 | PASSA |
| T08n | G1_OK=1 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0 | em todas as 2 varreduras: confere | PASSA |

### SEQ-STOP — STOP durante o avanço; partida só com o cilindro recuado e START

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T11a | STOP_OK=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T11b | START=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, START_P=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, START_P=1 | PASSA |
| T11c | B2=1 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | em todas as 3 varreduras: confere | PASSA |
| T11d | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, TR01=1 | PASSA |
| T11e | START=0, HMI_AUTO=0 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |

### SEQ-ENERGIA-E0 — energização com E0 acionada e START mantido

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T12a | E0_OK=1 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0 | em todas as 2 varreduras: confere | PASSA |
| T12b | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T12c | HMI_RESET=0 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | em todas as 3 varreduras: confere | PASSA |
| T12d | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | PASSA |

### SEQ-ENERGIA-OK — energização com permissivos válidos e START mantido desde a primeira varredura

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T12e | START=1, HMI_AUTO=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, INIT=1, START_P=0, SAFE=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, INIT=1, START_P=0, SAFE=1 | PASSA |
| T12f | — | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, START_P=0 | em todas as 3 varreduras: confere | PASSA |
| T12g | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, START_P=1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0, START_P=1 | PASSA |

### SEQ-RESET-START — reset com START mantido e reset com borda de START na mesma varredura

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T13a | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | PASSA |
| T13b | HMI_RESET=0 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | em todas as 3 varreduras: confere | PASSA |
| T13c | HMI_RESET=1, START=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, START_P=0 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, START_P=0 | PASSA |
| T13d | HMI_RESET=0 | 2 | em todas as 2 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0 | em todas as 2 varreduras: confere | PASSA |
| T13e | START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | PASSA |

### SEQ-RESET-MANTIDO — reset mantido durante a falha: só um pulso novo, com a causa removida, apaga

| Caso | Ação | Varreduras | Esperado | Obtido | Situação |
|---|---|---|---|---|---|
| T14a | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1, RST_OK=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1, RST_OK=1 | PASSA |
| T14b | G1_OK=1 | 3 | em todas as 3 varreduras: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=0, RUN=0, FAULT=1, M1=0, Y1=0, Y2=0, ALM_SAFE=1, RST_OK=0, SAFE=1 | em todas as 3 varreduras: confere | PASSA |
| T14c | HMI_RESET=1 | 1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SAFE=0, RST_OK=1 | fim: STEP_T=0, STEP_A=0, STEP_R=0, STEP_0=1, RUN=0, FAULT=0, M1=0, Y1=0, Y2=0, ALM_SAFE=0, RST_OK=1 | PASSA |
| T14d | HMI_RESET=0, START=1 | 1 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | fim: STEP_T=1, STEP_A=0, STEP_R=0, STEP_0=0, RUN=1, FAULT=0, M1=1, Y1=0, Y2=0 | PASSA |

## Invariantes (toda varredura com a simulação ligada)

| Invariante | Descrição | Violações |
|---|---|---|
| INV-1 | Y1 e Y2 nunca ligados juntos | 0 |
| INV-2 | no máximo uma etapa ativa (STEP_T, STEP_A, STEP_R); STEP_0 = nenhuma e sem FAULT (X0 e X4 exclusivas) | 0 |
| INV-3 | sem SAFE, M1 = Y1 = Y2 = 0 na mesma varredura | 0 |
| INV-4 | com FAULT, M1 = Y1 = Y2 = 0 | 0 |
| INV-5 | Y1 só sem B3; Y2 só sem B2 | 0 |
| INV-6 | RUN só sobe numa varredura com borda de START, INIT da varredura anterior, sem reset e com B2·¬B3 | 0 |
| INV-7 | M1 só no transporte com RUN ou no manual armado com JOG_M1, B2 e ¬B3 | 0 |
| INV-8 | STOP acionado: M1 = Y1 = Y2 = 0 na mesma varredura | 0 |

## Mutantes

Cada mutante é o programa com um defeito proposital; os mesmos casos precisam reprová-lo.

| Mutante | Defeito | Deve reprovar em | Casos reprovados | Invariantes violadas | Resultado |
|---|---|---|---|---|---|
| MUT1 | SAFE sem G1_OK: abrir a proteção não para o cilindro | T03 | 14 (T03, T03b, T05a, T05b, T05c, T05d, T08m, T08n, … (+6)) | — | REPROVADO COMO ESPERADO |
| MUT2 | sem intertravamento Y1/Y2: os dois JOGs juntos ligam avanço e retorno | T08c | 1 (T08c) | INV-1 | REPROVADO COMO ESPERADO |
| MUT3 | SAFE com ¬FAULT (como no gabarito): o reset não apaga a falha | T05b | 21 (T03b, T05b, T05c, T05d, T05e, T05f, T05g, T05h, … (+13)) | — | REPROVADO COMO ESPERADO |
| MUT4 | START pelo nível: com START mantido, o ciclo parte sozinho depois do reset | T13b | 4 (T12c, T12f, T13b, T13d) | INV-6 | REPROVADO COMO ESPERADO |
| MUT5 | TON_A retentivo (não zera fora da etapa): a falha volta depois do reset | T05i | 2 (T04c, T05i) | — | REPROVADO COMO ESPERADO |
| MUT6 | STOP só na partida: o selo de RUN passa por fora e o STOP não para o ciclo | T11a | 6 (T06d, T06e, T11a, T11b, T11c, T11d) | INV-8 | REPROVADO COMO ESPERADO |
| MUT7 | sem os limites B3/B2 nas válvulas: o JOG empurra além do fim de curso | T08b | 3 (T05f, T08b, T08j) | INV-5 | REPROVADO COMO ESPERADO |
| MUT8 | sem INIT: START mantido na energização parte o ciclo | T12e | 2 (T12e, T12f) | INV-6 | REPROVADO COMO ESPERADO |
| MUT9 | borda de START aceita na varredura do reset | T13c | 2 (T13c, T13d) | INV-6 | REPROVADO COMO ESPERADO |
| MUT10 | partida sem exigir o cilindro recuado: RUN sela fora de B2 | T05d, T11b | 4 (T05d, T11b, T11c, T11d) | INV-6 | REPROVADO COMO ESPERADO |
| MUT11 | manual sem MAN_ARM: JOG mantido volta a mover depois do STOP ou da volta da HMI | T08f, T08i | 2 (T08f, T08i) | — | REPROVADO COMO ESPERADO |
| MUT12 | reset pelo nível: reset mantido apaga a falha assim que a causa some, sem pulso novo | T14b | 1 (T14b) | — | REPROVADO COMO ESPERADO |

## Arquivos e hashes (SHA-256)

- `tp11-celula.json`: `412954806efbf5c0813dec9464321ce3f3451d544f3ba733d8df7a45e8f7ddab`
- `casos.json` (ferramental): `fc4b05ae502d4287c4d91e1aa488b35c7c5f271b778e7fae328b28501104552f`
