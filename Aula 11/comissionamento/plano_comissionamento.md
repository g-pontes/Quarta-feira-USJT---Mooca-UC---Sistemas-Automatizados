# Plano de comissionamento e startup — célula 11

Ordem segura: só se avança de fase quando a anterior foi aceita. Na simulação (equivalente a um FAT), as fases de
inspeção e energização ficam declaradas como procedimento; as demais foram executadas pelos casos de `../testes.csv`.

| Fase | Procedimento | Aceitação | Evidência na simulação |
|---|---|---|---|
| 1. Inspeção | conferir desenhos, `io.csv`, fiação NF de E0/G1/STOP, válvulas, pressão de ar, proteção e versão do programa | nenhuma pendência crítica aberta | `backup_manifest.md` (versões e SHA-256) |
| 2. Energização | energizar o controle com as saídas de potência bloqueadas; conferir que nada parte sozinho | RUN = 0, saídas em 0, START não conta na 1ª varredura | T12e, T12a |
| 3. Entradas | acionar E0, G1, STOP, START, B1, B2 e B3, um por vez | só a tag esperada muda; NF em 0 quando acionado | T03, T10a, T11a |
| 4. Saídas | em manual, pulsar M1, Y1 e Y2 com SAFE | movimento no sentido certo e retorno pelo fim de curso | T08a, T08b, T08j, T08k |
| 5. Manual | comandar cada atuador com os limites | SAFE e STOP sempre prioritários; JOG antigo não volta a mover | T08c–T08n |
| 6. Automático | ciclo nominal completo | ordem X1 → X2 → X3 → X1; uma etapa por vez; peça contada | T01, T02, T07a–T07d |
| 7. Falhas | retirar SAFE, provocar os dois timeouts e a falha de sensor | saídas em 0, FAULT e alarme; reset só com a causa removida; novo START | T03, T04, T05, T09, T10 |
| 8. Integração | perder a HMI; desligar o broker | controle local mantém a condição definida (P8); sem comando espúrio | T06a–T06e (HMI); broker: por construção, ver `hmi_rede.drawio` |
| 9. Aceite | repetir os casos na versão congelada e fechar pendências | `checklist_aceite.csv` sem item obrigatório aberto | `testes.csv` (versão v1.0.0) |

**Risco no startup.** Área isolada, uma pessoa no comando, emergência testada antes de qualquer movimento, primeiro
movimento em manual com velocidade reduzida (máquina real). A simulação não substitui essas medidas.
