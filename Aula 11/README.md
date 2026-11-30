# Aula 11

https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `io.csv` | tags, tipos, endereços, origem e estado seguro (40 tags, as mesmas do programa) |
| `requisitos.csv` | R01–R06 e premissas testadas → rungs e casos |
| `grafcet.drawio` + `grafcet.pdf` | páginas **Processo** (dispositivos e tags) e **GRAFCET** (ciclo nominal e falha) |
| `ladder/tp11-celula.json` | programa exportado do PLC Simulator Online; `ladder/programa_e_link.md` (como abrir, link) e `ladder/rungs.md` (descrição de cada rung) |
| `hmi_rede.drawio` + `hmi_rede.pdf` | páginas **HMI** (comando, estado e permissivo) e **Rede** (zonas, protocolos, tópicos MQTT) |
| `testes.csv` | 66 casos: requisito, versão, pré-condição, estímulo, esperado, obtido, evidência e conclusão |
| `casos_teste.csv`, `testes/` | saída do verificador (esperado × obtido varredura a varredura; resultados com SHA-256) |
| `backup_manifest.md` | arquivos, versões, SHA-256, onde ficam, como restaurar e como voltar à versão anterior |
| `comissionamento/` | plano de comissionamento por fases e checklist de aceite com pendências |
| `manutencao/` | plano de manutenção por modo de falha e árvore de diagnóstico "M1 não parte" |
| `evidencias/` | 11 capturas do PLC Simulator Online nos casos decisivos e PNG de cada página dos diagramas |

## Premissas (declaradas antes de modelar)

1. **Convenção elétrica.** E0_OK, G1_OK e STOP_OK vêm de contatos NF: 1 = normal; 0 = acionado ou cabo rompido.
   B1, B2, B3 e START são NA. Saídas em 0 = estado seguro.
2. **Fontes de comando.** Painel local cabeado: E0, STOP e START. HMI (rede local): modo, reset e comandos manuais
   (segurar para mover). HMI_OK é o estado da comunicação informado pelo driver.
3. **Ciclo contínuo** enquanto RUN: depois do retorno (B2), a esteira volta a andar.
4. **Separação:** o avanço retira a peça da estação; se B1 continuar ativo, o cilindro avança de novo (T07d).
5. **Cilindro:** válvula de centro fechado (sem comando, para onde está); a partida exige o cilindro recuado.
6. **STOP e troca de modo** são parada de ciclo (não falha): RUN cai, as etapas zeram, nova partida com START.
7. **Falha de sensor:** B2 e B3 juntos. **Timeouts:** 3 s no avanço e no retorno (valor didático).
8. **Comunicação:** perda da HMI → automático continua, comandos da HMI ignorados, manual para, ALM_COM. Perda do
   broker → nada muda no controle (o CLP não depende da supervisão).
9. **START por borda**, que não vale na primeira varredura (INIT) nem na do reset.
10. Sem entradas analógicas: os testes de faixa não se aplicam.

## Como funciona

- **SAFE = E0_OK · G1_OK** é o permissivo físico. Perda de SAFE, timeout ou falha de sensor memorizam um alarme de
  falha; **FAULT** (etapa X4) = alarmes de falha memorizados (ALM_SAFE, ALM_SENSOR, ALM_A_TIMEOUT, ALM_R_TIMEOUT).
  ALM_COM (perda da HMI) é aviso: não ativa FAULT. As saídas exigem SAFE e ¬FAULT em série. A indicação de etapa é
  exclusiva: em falha, X4 (FAULT = 1) e não X0 (STEP_0 = 0).
- **RUN** = SAFE · ¬FAULT · STOP_OK · automático · (↑START com o cilindro recuado + RUN). O reset vale pela borda (um
  pulso por reconhecimento): apaga a falha só com a causa removida, um reset mantido não reconhece a falha quando a
  causa some (T14) e o reset nunca dá partida: é preciso um START novo.
- **GRAFCET → Ladder:** etapas X1 transporte (M1), X2 avanço (Y1), X3 retorno (Y2) como memórias SET/RESET; as
  transições são calculadas antes dos disparos, a partir das etapas do início da varredura; sem RUN, as etapas zeram.
- **Manual:** cada comando respeita SAFE, STOP, os fins de curso (Y1 só sem B3, Y2 só sem B2, M1 só com B2) e o
  intertravamento Y1/Y2. Depois de STOP ou perda da HMI, o comando mantido não volta a mover (MAN_ARM): é preciso
  soltar e comandar de novo.
- **MQTT** (`fabrica/celula11/estado`, `producao`, `alarme`, `manutencao`): só sai do gateway para cima; QoS e
  retenção justificados na página Rede. MQTT não comanda a célula.

## Como foi conferido

| Conferência | Resultado |
|---|---|
| Casos com esperado escrito antes, no motor do PLC Simulator Online (13 sequências, 270 varreduras) | **66/66** aprovados |
| Motor da plataforma × interpretador independente, varredura a varredura | **3 510/3 510** registros idênticos |
| Invariantes em toda varredura (Y1·Y2 nunca; uma etapa, X0 e X4 exclusivas; sem SAFE, STOP ou com FAULT nada se move; fins de curso; partida só por borda válida) | **8/8** sem violação |
| Programas com defeito proposital (12 mutantes) | **12/12** reprovados nos casos previstos |
| Capturas da interface conferidas contra o estado do motor | **11/11** |
| Mesmas tags em `io.csv`, programa, diagramas e testes | 40/40 |

Fronteira do timeout: com o avanço ativo e sem B3, 45 varreduras (2 970 ms) ainda sem falha; na 46ª (3 036 ms) o
alarme, a falha e o desligamento de Y1 acontecem na mesma varredura (T04a, T04b).

Para reproduzir (repositório de trabalho, `Entregas/TP11/simulacao/`): `python gera.py tp11-celula`, `node chrome.mjs
abre <porta> <perfil>`, `node testa_nativo.mjs tp11-celula`, `node captura.mjs tp11-celula`, `python verifica.py
tp11-celula`, `python diagramas.py`, `python dossie.py`.

## Decisões onde o enunciado e o gabarito divergem

- **SAFE:** o enunciado define E0_OK · G1_OK; o gabarito acrescenta ¬FAULT e exige SAFE para sair da falha, o que
  impede o rearme. Adotado o permissivo físico, com FAULT separado (o mutante MUT3 reproduz a outra forma e reprova).
- **Testes:** seguidos os T01–T06 do enunciado; T07–T14 cobrem o que eles não cobrem (retorno por B2, manual,
  fronteira do timeout, falha de sensor, STOP, energização, reset com START, reset mantido).
- **Firewall e Modbus TCP:** o gateway (na DMZ) é o cliente e abre a conexão no CLP (porta 502); os dados voltam na
  resposta. A regra do firewall segue a direção da conexão (só gateway → CLP, TCP/502) e o gateway usa só funções de
  leitura; o fluxo de dados desenhado (CLP → gateway) é o sentido da informação, não o da conexão.
- **Figura do GRAFCET do gabarito** não foi copiada (setas e retorno por B2 inconsistentes com a tabela); etapas
  chamadas X0–X4 para não confundir com a emergência E0.
- **Arquivos:** nomes do enunciado na raiz; os extras sugeridos no gabarito em pastas. Diagramas em dois arquivos com
  duas páginas cada (Processo, GRAFCET, HMI, Rede). Planilha on-line não usada: os CSVs têm as mesmas colunas.

## Checklist antes da entrega

- [x] Fontes editáveis (`.drawio`, `.json`) e versões de leitura (`.pdf`, `.png`, `.md`) incluídas.
- [x] Nenhuma credencial ou dado sensível no repositório.
- [x] Casos de teste com versão, obtido, evidência e conclusão.
- [x] Mesmos identificadores em requisitos, tags, GRAFCET, Ladder, HMI e testes.
- [x] Link público do programa com permissão de leitura, conferido sem sessão:
  https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK
- [x] Pendências e limites declarados (abaixo e em `comissionamento/checklist_aceite.csv`).

## Limites

A simulação demonstra coerência lógica; **não certifica segurança nem desempenho de uma máquina real**. Numa máquina
real, a parada de emergência e a proteção são tratadas por dispositivos e CLP de segurança, não só pelo programa. O
tempo do simulador é contado em varreduras de 66 ms. Protocolo de campo e topologia da rede são exemplos declarados.
A plataforma exibiu um aviso de migração para outro editor durante os testes; os resultados valem para a versão
registrada em `testes/resultados.json`.
