# Rungs do programa `tp11-celula.json`

Versão v1.0.0 (tp11-celula.json SHA-256 412954806efbf5c0). Ordem de execução; o comentário de cada rung está gravado no programa (o PLC Simulator Online guarda o comentário, mas a interface não o exibe).

| # | Rung | Descrição |
|---|---|---|
| 1 | S1 | R01: permissivo físico SAFE = E0_OK · G1_OK (contatos NF: 1 = normal; cabo rompido = 0). |
| 2 | S2 | R06: reset deliberado: RST_OK = ↑HMI_RESET · HMI_OK (um pulso por reconhecimento; reset mantido não apaga a falha depois que a causa some). |
| 3 | A1 | R05: perda de SAFE (E0 ou G1) memoriza ALM_SAFE. |
| 4 | A2 | R06: ALM_SAFE só apaga com reset e SAFE de volta. |
| 5 | A3 | R05: falha de sensor (B2 e B3 juntos, fisicamente impossível) memoriza ALM_SENSOR. |
| 6 | A4 | R06: ALM_SENSOR apaga com reset quando B2 e B3 deixam de estar juntos. |
| 7 | T1 | R05: TON_A (3 s) conta o avanço sem B3 (etapa do início da varredura). |
| 8 | T2 | R05: TON_R (3 s) conta o retorno sem B2. |
| 9 | A5 | R05: timeout de avanço memoriza ALM_A_TIMEOUT. |
| 10 | A6 | R06: ALM_A_TIMEOUT apaga com reset fora da etapa de avanço. |
| 11 | A7 | R05: timeout de retorno memoriza ALM_R_TIMEOUT. |
| 12 | A8 | R06: ALM_R_TIMEOUT apaga com reset fora da etapa de retorno. |
| 13 | F1 | R05: FAULT (etapa X4) = alarmes de falha memorizados (ALM_SAFE, ALM_SENSOR, ALM_A_TIMEOUT, ALM_R_TIMEOUT); ALM_COM não ativa FAULT. |
| 14 | P1 | R06/P9/P10: START_P = ↑START · INIT · ¬RST_OK (borda; não vale na 1ª varredura nem na do reset). |
| 15 | P2 | R01/R06/P6: RUN = SAFE · ¬FAULT · STOP_OK · HMI_AUTO · (START_P · B2 · ¬B3 + RUN); o cilindro recuado é exigido só na partida. |
| 16 | P3 | R04/P8: manual armado (selo) só com os comandos soltos: MAN_ARM = ¬HMI_AUTO · STOP_OK · HMI_OK · SAFE · ¬FAULT · (nenhum JOG + MAN_ARM). STOP, perda da HMI ou de SAFE, falha ou parada da simulação desarmam. |
| 17 | TR01 | X0→X1: RUN · nenhuma etapa · B2 · ¬B3. |
| 18 | TR12 | R02: X1→X2: STEP_T · RUN · B1. |
| 19 | TR23 | R03: X2→X3: STEP_A · RUN · B3. |
| 20 | TR31 | R03: X3→X1: STEP_R · RUN · B2 (peça separada). |
| 21 | D01 | TR01: ativa X1 (transporte). |
| 22 | D12 | TR12: desativa STEP_T e ativa STEP_A. |
| 23 | D23 | TR23: desativa STEP_A e ativa STEP_R. |
| 24 | D31 | TR31: desativa STEP_R e ativa STEP_T. |
| 25 | D00 | P6/R05: sem RUN (STOP, manual, falha) todas as etapas são desativadas (X0). |
| 26 | O1 | R01/R02/R04: M1 = SAFE · ¬FAULT · (RUN · STEP_T + manual: MAN_ARM · STOP_OK · HMI_OK · JOG_M1 · B2 · ¬B3). |
| 27 | O2 | R02/R04: Y1 = SAFE · ¬FAULT · ¬B3 · ¬Y2 · (RUN · STEP_A + manual: … · JOG_AV · ¬JOG_RET). |
| 28 | O3 | R03/R04: Y2 = SAFE · ¬FAULT · ¬B2 · ¬Y1 · (RUN · STEP_R + manual: … · JOG_RET · ¬JOG_AV). |
| 29 | C1 | P8: ALM_COM = ¬HMI_OK (perda da HMI; o controle local continua). |
| 30 | C2 | produção: C_PROD conta cada peça separada (TR31). |
| 31 | C3 | manutenção: C_TIMEOUT conta os timeouts (borda de ALM_A_TIMEOUT + ALM_R_TIMEOUT). |
| 32 | X0 | STEP_0 = nenhuma etapa ativa e sem falha (X0 e X4 exclusivas na indicação da HMI). |
| 33 | IN | P10: INIT vale 1 a partir da 2ª varredura (último rung). |
