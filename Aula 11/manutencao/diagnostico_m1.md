# Diagnóstico — "M1 não parte"

Primeiro **conter** (área segura, sem forçar saídas nem jumpear permissivos) e **registrar** hora, modo, etapa,
alarmes e estados de E/S. Depois isolar por camada, da lógica para a potência; cada hipótese tem um teste que a
distingue das outras.

| # | Hipótese | Teste discriminante | Confirma se | Ação |
|---|---|---|---|---|
| 1 | permissivo ausente | observar SAFE, E0_OK, G1_OK e STOP_OK | SAFE = 0 ou STOP_OK = 0 | normalizar E0/G1/STOP; RESET; START |
| 2 | falha ativa | observar FAULT e os `ALM_…` | FAULT = 1 | tratar a causa do alarme; RESET |
| 3 | modo ou partida | observar HMI_AUTO, RUN e a borda de START | HMI_AUTO = 0 ou RUN = 0 | automático; START com cilindro recuado (B2 = 1, B3 = 0) |
| 4 | etapa incorreta | observar STEP_T (rung O1) | RUN = 1 e STEP_T = 0 | ver por que TR01/TR31 não dispararam (B2, B3) |
| 5 | saída ou módulo | comparar bobina lógica M1, LED do cartão e tensão no borne | lógica = 1 e borne = 0 | cartão/fusível de saída |
| 6 | contator | medir tensão na bobina do contator | tensão correta sem atuação | trocar contator |
| 7 | potência ou motor | medir fases e o relé de sobrecarga | contator fechado sem corrente/movimento | proteção, cabos, motor |

Só depois de confirmar a causa: corrigir, repetir o caso de teste correspondente (T01 para partida, T03 para
permissivos) e registrar no plano de manutenção. Apagar o alarme sem registro elimina a oportunidade de aprender.
