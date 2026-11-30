# Aula 10

## Arquivos

- [`modbus/mapa_modbus.xlsx`](modbus/mapa_modbus.xlsx) — abas **Mapa** (referência, base, offset por fórmula, área, tipo, comprimento, ordem, escala, unidade, acesso e funções), **Servidor** (política declarada do servidor didático), **Requisições** (16 pedidos, com a resposta calculada por fórmula na ordem de validação do Modbus) e **Conversão** (valores conhecidos de escala e de FLOAT32, decodificados por fórmula).
- [`opcua/tags_opcua.csv`](opcua/tags_opcua.csv) — dicionário dos seis nós: NodeId, BrowseName, tipo, unidade, faixa, AccessLevel, permissão de cada papel, origem Modbus, conversão, política de qualidade e de timestamp e tópico MQTT derivado.
- [`mqtt/mqtt.drawio`](mqtt/mqtt.drawio) — fonte editável no diagrams.net, com quatro páginas: arquitetura com as três zonas, rastreabilidade (Modbus → OPC UA → MQTT → quem recebe), falha T03 e falha T13; [`evidencias/diagramas.pdf`](evidencias/diagramas.pdf) — versão de leitura.
- [`mqtt/roteamento.xlsx`](mqtt/roteamento.xlsx) — abas **Tópicos** (contrato, QoS, RETAIN e justificativas), **Payload**, **ACL**, **Assinaturas**, **Consumidores**, **Roteamento** (publicação × filtro, com os níveis separados por fórmula), **Curingas** (dez publicações × três filtros) e **QoS_RETAIN**.
- [`testes/casos_teste.csv`](testes/casos_teste.csv) — T01–T19 com cenário, estímulo, esperado, critério, obtido e conclusão; [`testes/resultados.json`](testes/resultados.json) — resultado da conferência e SHA-256 dos arquivos; [`testes/calculo-excel.json`](testes/calculo-excel.json) — o valor de cada célula com fórmula, calculado pelo próprio Excel, com o SHA-256 da planilha calculada.
- [`planilha/TP10-integracao-T101.xlsx`](planilha/TP10-integracao-T101.xlsx) — a planilha única com as abas Modbus, OPC_UA, MQTT, ACL, Roteamento, Riscos e Testes, e as dos exercícios adicionais (Fluxos, Comparação e Falhas). As abas repetidas são idênticas às dos arquivos separados (o verificador confere).
- [`evidencias/`](evidencias/) — páginas do diagrama e abas das planilhas, calculadas pelo Excel.

Os arquivos `.xlsx` abrem no Excel e importam no Google Planilhas. Nenhum arquivo contém senha, chave ou certificado: a autenticação prevista é por certificado, guardado fora do repositório.

## Como rastrear uma variável

Exemplo, a temperatura: **TEMP_REAL** fica em `40002–40003` (offsets 1–2, holding registers, FLOAT32 com a palavra alta em 40002) → o gateway lê com **FC03** e publica o nó `ns=2;s=T101.Temp` (Double, °C, somente leitura, com StatusCode e SourceTimestamp) → o publisher envia `fabrica/linha1/tanque101/temperatura` (QoS 1, retida, expira em 30 s) e, nas transições do alarme, `fabrica/linha1/tanque101/alarme` → recebem `alarme-t101`, `historiador`, `hmi-linha1` e `manutencao`, porque a assinatura de cada um está contida na sua ACL. A página **2 Rastreabilidade** do diagrama faz esse caminho para os seis nós.

![Rastreabilidade](evidencias/rastreabilidade.png)

## Arquitetura

![Arquitetura](evidencias/arquitetura.png)

| Nó | Zona | Papel |
|---|---|---|
| ES-T101 | Zona de Controle | LT-101 (nível), TT-101 (temperatura) e contator/retorno da P-101 |
| CLP-T101 | Zona de Controle | servidor Modbus TCP (porta 502, Unit ID 1); permissivos e intertravamentos da P-101 |
| GW-T101 | Zona de Integração | cliente Modbus TCP do CLP; servidor OPC UA (ns=2) com qualidade e timestamp |
| PUB-T101 | Zona de Integração | cliente OPC UA (papel Leitura); publica temperatura, nível, estado e alarme |
| BRK-01 | Zona de Integração | MQTT 5.0 sobre TLS (8883); autentica por certificado, aplica ACL por tópico e guarda retidas |
| HMI-L1 | Zona de Serviços | exibe temperaturas da linha 1 (MQTT); comanda a P-101 e o setpoint (OPC UA, papel Operador) |
| HIST-01 | Zona de Serviços | armazena as temperaturas autorizadas de todas as linhas |
| ALM-T101 | Zona de Serviços | recebe e notifica os alarmes do tanque |
| MAN-01 | Zona de Serviços | diagnóstico restrito aos tópicos aprovados do T-101 |

O firewall **FW-01** separa as zonas com negação por padrão (aba Fluxos da planilha única):

| Regra | Ação | Origem | Destino | Protocolo | Porta | Controle |
|---|---|---|---|---|---|---|
| R1 | permitir | GW-T101 | CLP-T101 | Modbus TCP | 502 | só o IP do gateway; funções 01–06 nos offsets do mapa (função mínima) |
| R2 | permitir | HMI-L1, HIST-01, ALM-T101, MAN-01 | BRK-01 | MQTT 5.0 | 8883 | TLS mútuo, identidade por certificado e ACL por tópico |
| R3 | permitir | HMI-L1 | GW-T101 | OPC UA | 4840 | SignAndEncrypt, trust list e papel Operador |
| N1 | negar | BRK-01 | CLP-T101 | qualquer | qualquer | o broker não alcança o controle (movimento lateral) |
| N2 | negar | PUB-T101 | CLP-T101 | qualquer | qualquer | o publisher só lê o OPC UA do gateway |
| N3 | negar | HMI-L1, HIST-01, ALM-T101, MAN-01 | CLP-T101, ES-T101 | qualquer | qualquer | Serviços nunca alcança o Controle |
| N4 | negar | CLP-T101, ES-T101 | HMI-L1, HIST-01, ALM-T101, MAN-01 | qualquer | qualquer | o Controle não abre conexão para Serviços |
| N0 | negar | qualquer | qualquer | qualquer | qualquer | negação por padrão: o que não está permitido acima é negado |

O broker fica na Integração: os consumidores de Serviços só abrem conexão até ele (R2) e nunca até o Controle. Comando e setpoint não passam pelo MQTT: só pelo OPC UA, em sessão SignAndEncrypt com o papel Operador (R3).

## Mapa Modbus

Servidor `CLP-T101`, Modbus TCP, porta 502, Unit ID 1 (a confirmar). O protocolo transmite o offset, contado a partir de zero; a referência exibida soma a base da área.

| Variável | Referência | Offset | Área | Tipo | Ordem | Unidade | Acesso | Leitura | Escrita | Tag OPC UA |
|---|---|---|---|---|---|---|---|---|---|---|
| P101_CMD | 00001 | 0 | Coil | BOOL | — | - | RW | 01 | 05 | `ns=2;s=P101.Cmd` |
| P101_RUN | 10001 | 0 | Discrete Input | BOOL | — | - | R | 02 | — | `ns=2;s=P101.Run` |
| LT101_RAW | 30001 | 0 | Input Register | UINT16 | byte alto primeiro | count | R | 04 | — | `ns=2;s=T101.LevelRaw` |
| SP_NIVEL | 40001 | 0 | Holding Register | UINT16 | byte alto primeiro | 0,1 % | RW | 03 | 06 | `ns=2;s=T101.LevelSP` |
| TEMP_REAL | 40002–40003 | 1–2 | Holding Register | FLOAT32 | ABCD | °C | R | 03 | — | `ns=2;s=T101.Temp` |

- **Leitura conjunta de SP_NIVEL e TEMP_REAL:** FC03, offset 0, quantidade 3. SP_NIVEL usa 0,1 % por contagem (550 → 55,0 %); TEMP_REAL usa IEEE 754 com a palavra alta em 40002 (`429Ch CCCDh` → 78,4 °C).
- **Ordem das palavras:** a ordem ABCD é hipótese a confirmar no manual. O teste de ordem precisa de um valor com palavra baixa não nula: 25,0 °C é `41C8h 0000h`, e com as palavras trocadas dá um número perto de zero, ainda dentro da faixa; 78,4 °C trocado dá −107 615 456 °C e é detectado (T10).
- **Endereço inválido:** FC03 no offset 3 (40004) ou do offset 2 com quantidade 2 devolve a exceção 02, sem valor (T02). A aba Requisições cobre também as exceções 01 (FC16 não suportada) e 03 (quantidade fora de 1–125 e valor ilegal no FC05).
- **Escrita de P101_CMD:** FC05 com FF00h ou 0000h, só pelo papel Operador; o CLP continua aplicando os permissivos, e a confirmação de partida é `P101.Run`, não o eco do FC05 (T11).

## Dicionário OPC UA

| NodeId | BrowseName | Tipo | Unidade | Faixa | AccessLevel | Operador | Leitura | Origem | Tópico |
|---|---|---|---|---|---|---|---|---|---|
| `ns=2;s=P101.Cmd` | StartCommand | Boolean | - | false/true | CurrentWrite | CurrentWrite | — | 00001 / FC05 | — |
| `ns=2;s=P101.Run` | Running | Boolean | - | false/true | CurrentRead | CurrentRead | CurrentRead | 10001 / FC02 | `fabrica/linha1/tanque101/estado` |
| `ns=2;s=T101.LevelRaw` | LevelRaw | UInt16 | count | 0..65535 | CurrentRead | CurrentRead | CurrentRead | 30001 / FC04 | — |
| `ns=2;s=T101.Level` | Level | Double | % | 0..100 | CurrentRead | CurrentRead | CurrentRead | 30001 / FC04 | `fabrica/linha1/tanque101/nivel` |
| `ns=2;s=T101.LevelSP` | LevelSetpoint | Double | % | 0..100 | CurrentRead, CurrentWrite | CurrentRead, CurrentWrite | CurrentRead | 40001 / FC03 | — |
| `ns=2;s=T101.Temp` | Temperature | Double | °C | -20..150 | CurrentRead | CurrentRead | CurrentRead | 40002 / FC03 | `fabrica/linha1/tanque101/temperatura` |

- **Papéis:** Operador só na HMI (`hmi-linha1`); Leitura no publisher (`pub-t101`). AccessLevel diz o que o nó admite; a permissão do papel diz o que aquele usuário pode fazer. Escrita em nó somente leitura: BadNotWritable; papel sem permissão: BadUserAccessDenied; setpoint fora de 0–100 %: BadOutOfRange, sem transação Modbus.
- **Qualidade:** Good na leitura boa; UncertainEngineeringUnitsExceeded fora da faixa, com o valor lido, sem substituir a última amostra Good; UncertainNoCommunicationLastUsableValue com o valor da última amostra Good na falha transitória (timeout, 04, 06); BadCommunicationError depois de 3 ciclos sem leitura; BadConfigurationError na exceção 01 ou 02; BadNoCommunication sem amostra Good (depois de reiniciar, até a primeira leitura boa).
- **Tempo:** SourceTimestamp (OPC 10000-4, 7.11.3) = instante da leitura boa; em Uncertain ou Bad, instante do ciclo que reconheceu ou manteve o status (a última tentativa de recuperação); nulo sem valor da origem (BadNoCommunication depois de reiniciar). O instante da última leitura boa fica à parte (valueTs no MQTT). ServerTimestamp = instante em que o servidor processou. Ciclo de leitura de 1 s, timeout de 500 ms.
- `T101.Level` não tem registrador próprio: é o bruto `LT101_RAW` convertido para % (escala didática 0–65535 → 0–100 %, a calibrar). Os demais nós correspondem um a um às variáveis Modbus.

## Contrato MQTT

| Tópico | Origem | Unidade | QoS | RETAIN | Expira (s) | Recebem |
|---|---|---|---|---|---|---|
| `fabrica/linha1/tanque101/temperatura` | `ns=2;s=T101.Temp` | degC | 1 | sim | 30 | alarme-t101, historiador, hmi-linha1, manutencao |
| `fabrica/linha1/tanque101/nivel` | `ns=2;s=T101.Level` | % | 1 | sim | 30 | alarme-t101, manutencao |
| `fabrica/linha1/tanque101/estado` | `ns=2;s=P101.Run` | bool | 1 | sim | 30 | alarme-t101, manutencao |
| `fabrica/linha1/tanque101/alarme` | `ns=2;s=T101.Temp` | degC | 1 | não | — | alarme-t101, manutencao |

Payload JSON (`schemaVersion` 1), exemplo da temperatura:

```json
{
  "source": "T101",
  "eventId": "9b6f0c3e-2d4a-5f1b-8c7e-1a2b3c4d5e6f",
  "ts": "2026-11-10T20:00:00Z",
  "valueTs": "2026-11-10T20:00:00Z",
  "value": 78.4,
  "unit": "degC",
  "quality": "GOOD",
  "alarm": "HIGH",
  "schemaVersion": 1
}
```

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `source` | string | sim | identificador estável do ativo |
| `eventId` | string | sim | identidade da publicação: um novo a cada mensagem gerada; a reentrega do QoS 1 repete o mesmo; é a chave da duplicata |
| `ts` | string ISO 8601 | sim | UTC com Z, = SourceTimestamp: instante da leitura (GOOD) ou do ciclo que reconheceu ou manteve o UNCERTAIN ou o BAD; mede a atualidade da mensagem |
| `valueTs` | string ISO 8601 | sim | UTC com Z: instante da amostra de onde veio value (idade do valor); igual a ts no GOOD e no UNCERTAIN fora da faixa; a última amostra Good, anterior a ts, quando value é o último valor utilizável |
| `value` | number | sim | valor na unidade do tópico; 0/1 no estado |
| `unit` | string | sim | a unidade do tópico na aba Tópicos |
| `quality` | string | sim | GOOD ← Good; UNCERTAIN ← Uncertain*; BAD ← Bad* |
| `alarm` | string | condicional | obrigatório na temperatura com GOOD e no alarme; ausente nos demais |
| `schemaVersion` | integer | sim | versão do contrato; o consumidor rejeita versão desconhecida |

Publicação na mudança (banda morta de 0,5 °C ou 0,5 %), na mudança de qualidade e pelo menos a cada 10 s. O alarme vai a HIGH acima de 75,0 °C e volta a NORMAL abaixo de 73,0 °C; cada transição é uma mensagem sem retenção, e o estado atual do alarme segue no campo `alarm` da temperatura retida.

| Cliente | Nó | Permissão mínima | Assinatura usada | Papel |
|---|---|---|---|---|
| `pub-t101` | PUB-T101 | PUBLISH `fabrica/linha1/tanque101/#` | — | publica os indicadores do tanque |
| `hmi-linha1` | HMI-L1 | SUBSCRIBE `fabrica/linha1/+/temperatura` | `fabrica/linha1/+/temperatura` | exibe as temperaturas da linha 1, sem estados de motores |
| `historiador` | HIST-01 | SUBSCRIBE `fabrica/+/+/temperatura` | `fabrica/+/+/temperatura` | armazena as temperaturas autorizadas |
| `alarme-t101` | ALM-T101 | SUBSCRIBE `fabrica/linha1/tanque101/#` | `fabrica/linha1/tanque101/#` | recebe e notifica os alarmes do tanque |
| `manutencao` | MAN-01 | SUBSCRIBE `fabrica/linha1/tanque101/#` | `fabrica/linha1/tanque101/#` | diagnóstico restrito aos tópicos aprovados (os do T-101) |

Autenticação de todos por certificado de cliente (TLS mútuo, porta 8883). Cada assinatura precisa estar contida na ACL do cliente; nenhuma ACL cobre a planta inteira. Os consumidores rejeitam payload sem campo obrigatório, com unidade diferente da do contrato, `schemaVersion` desconhecido ou `valueTs` incoerente com `ts`; descartam a reentrega do QoS 1 pelo `eventId`, que identifica a publicação; marcam como desatualizado o que tem `ts` acima de 30 s.

Três campos separam três coisas. `eventId` diz **qual** mensagem é: a reentrega repete o mesmo, e uma publicação nova, mesmo com valor igual, tem outro. `ts` é o SourceTimestamp do OPC UA: o instante da leitura ou, em UNCERTAIN e BAD, o do ciclo que reconheceu ou manteve o status. `valueTs` é o instante da amostra de onde veio o número em `value`, a idade dele. Na falha de comunicação, o gateway expõe o valor da última amostra Good, com UncertainNoCommunicationLastUsableValue; uma leitura fora da faixa (UncertainEngineeringUnitsExceeded) é recebida e publicada, mas não substitui a última amostra Good (T19). Na queda do servidor Modbus (T03), GOOD, UNCERTAIN e BAD têm o mesmo `valueTs`, e por isso a idade da medição não pode servir de chave: os consumidores tomariam as mudanças de qualidade por duplicatas.

## Roteamento e curingas

| Caso | Publicação | Filtro | Esperado | Obtido | Motivo |
|---|---|---|---|---|---|
| RT01 | `fabrica/linha1/tanque101/temperatura` | `fabrica/linha1/+/temperatura` | SIM | SIM | + ocupa tanque101 e o último nível é temperatura |
| RT02 | `fabrica/linha2/tanque101/temperatura` | `fabrica/linha1/+/temperatura` | NÃO | NÃO | o segundo nível é linha2, não linha1 |
| RT03 | `fabrica/linha1/motor03/estado` | `fabrica/linha1/#` | SIM | SIM | # aceita os descendentes de fabrica/linha1 |
| RT04 | `fabrica/linha1` | `fabrica/linha1/+` | NÃO | NÃO | falta um nível para o + |
| RT05 | `fabrica/linha1` | `fabrica/linha1/#` | SIM | SIM | # também representa o próprio nível pai |
| RT06 | `fabrica/linha1/forno02/temperatura` | `fabrica/linha1/+/temperatura` | SIM | SIM | + ocupa forno02 |
| RT07 | `fabrica/linha1/motor03/estado` | `fabrica/linha1/+/temperatura` | NÃO | NÃO | o último nível é estado |
| RT08 | `fabrica/linha1/setorA/tanque101/temperatura` | `fabrica/linha1/+/temperatura` | NÃO | NÃO | há um nível a mais; + ocupa só um |
| RT09 | `fabrica/linha1/tanque101/temperatura` | `fabrica/+/+/temperatura` | SIM | SIM | os dois + ocupam linha1 e tanque101 |
| RT10 | `fabrica/linha1/tanque101/alarme` | `fabrica/linha1/tanque101/#` | SIM | SIM | # aceita alarme, descendente de tanque101 |
| RT11 | `fabrica/linha1/tanque101/nivel` | `fabrica/+/+/temperatura` | NÃO | NÃO | o último nível é nivel |
| RT12 | `Fabrica/linha1/tanque101/temperatura` | `fabrica/linha1/+/temperatura` | NÃO | NÃO | tópicos diferenciam maiúsculas: Fabrica ≠ fabrica |
| RT13 | `$SYS/broker/clients` | `#` | NÃO | NÃO | filtro que começa com curinga não casa com tópico que começa com $ |
| RT14 | `fabrica/linha1/motor03/estado` | `fabrica/linha1/tanque101/#` | NÃO | NÃO | o terceiro nível é motor03, não tanque101 |

Na aba Curingas, 10 publicações × 3 filtros (`fabrica/+/temperatura`, `fabrica/linha1/#`, `fabrica/linha1/tanque101/temperatura`): 30/30 obtidos iguais ao esperado escrito antes, com casos de nível faltando, nível a mais, raiz trocada, último nível trocado, maiúscula e nível vazio.
A planilha separa os níveis por fórmula, mas não decide a correspondência: o obtido vem do algoritmo de `verifica.py`, que segue a seção 4.7 do MQTT 5.0, é conferido por uma segunda implementação (expressão regular) em 9332 tópicos × 26 filtros, com 0 discordâncias, e passa nos 19 exemplos da própria especificação.

## QoS e retenção

| Cenário | QoS | RETAIN | Justificativa | No T-101 |
|---|---|---|---|---|
| telemetria frequente que tolera perda | 0 | não | amostra seguinte substitui a perdida; menor custo | não usado no T-101 (nenhum sinal tem amostragem rápida) |
| estado atual da bomba P-101 | 1 | sim | o novo assinante precisa do estado mais recente; duplicata inofensiva | fabrica/linha1/tanque101/estado |
| alarme com duplicidade tratada | 1 | não | confirma a entrega; o consumidor descarta a duplicata pelo eventId | fabrica/linha1/tanque101/alarme |
| evento transitório de botão | 1 | não | reter entregaria um evento antigo a quem assina depois | não há botão em MQTT: comandos só pelo OPC UA |
| operação com custo alto de duplicidade | avaliar 2 | não | só se o requisito justificar o custo e o fluxo estiver preparado | nenhuma: comando e setpoint ficam no OPC UA |

QoS trata a entrega entre dois pares MQTT; RETAIN guarda o último estado no broker. Nenhum dos dois comprova que a bomba ligou, e a retida não substitui o histórico.

## Segurança: riscos e controles

| Risco | Exemplo | Controle | Teste |
|---|---|---|---|
| escrita indevida | coil P101_CMD acionado por cliente não autorizado | papel Operador só na HMI; Leitura não escreve; FC05/06 só pelo gateway (R1); servidor sem FC15/16 | T09, T06 |
| tag falsa | servidor OPC UA não confiável oferece tags | certificados de aplicação e trust list; SignAndEncrypt | T15 |
| assinatura ampla | cliente recebe a planta toda (fabrica/#) | ACL por tópico; assinatura contida na ACL; nenhuma ACL da planta inteira | T06, T04 |
| mensagem antiga | estado retido interpretado como atual | ts obrigatório, validade de 30 s no consumidor e expiração da retida em 30 s | T05, T13 |
| movimento lateral | broker alcança o CLP | negação por padrão no FW-01; só R1 chega ao CLP | T17 |
| credencial exposta | senha publicada no GitHub | autenticação por certificado; nenhum segredo nos arquivos; o verificador procura senha, chave e token | S5 |
| ordem de palavras errada | TEMP_REAL lido com as palavras trocadas | ordem ABCD declarada; teste com palavra baixa não nula; faixa de engenharia | T10 |
| comando remoto contorna o intertravamento | eco do FC05 tomado como bomba ligada | permissivos no CLP; a confirmação é P101.Run, não o eco | T11 |

## Testes

O esperado de cada caso foi escrito na especificação antes de qualquer execução. O obtido vem dos simuladores do verificador (servidor Modbus, gateway OPC UA, broker, consumidores e firewall) alimentados pelos arquivos entregues; é inspeção documental, não medição em rede.

| ID | Cenário | Esperado | Obtido | Conclusão |
|---|---|---|---|---|
| T01 | ler 40001 com FC03 | resposta com 3 registradores; SP_NIVEL = 55,0 % e TEMP_REAL = 78,4 °C, ambos Good; na escala, brutos 0, 500 e 1000 dão 0,0, 50,0 e 100,0 %, e 1001 dá 100,1 % com UncertainEngineeringUnitsExceeded | resposta dados com [550, 17052, 52429]; SP_NIVEL 55,0 % Good; TEMP_REAL 78,4 °C Good; escala: 0 → 0,0 % Good; 500 → 50,0 % Good; 1000 → 100,0 % Good; 1001 → 100,1 % UncertainEngineeringUnitsExceeded | aprovado |
| T02 | ler offset inexistente | exceção 02 (Illegal Data Address) nos dois pedidos, função 83h; nenhum valor entregue, nem zero | FC03 offset 3 qtd 1: exceção 02; FC03 offset 2 qtd 2: exceção 02; função de resposta 83h; valores entregues: 0 | aprovado |
| T03 | qualidade OPC UA Bad (servidor Modbus interrompido) | nos ciclos de 20:00:01 e 20:00:02, T101.Temp fica com 78,4 e UncertainNoCommunicationLastUsableValue; no de 20:00:03, BadCommunicationError; no de 20:00:04, Good de novo; o SourceTimestamp marca a leitura e, na falha, o ciclo que reconheceu ou manteve o status (20:00:01, 20:00:02, 20:00:03), e a última leitura boa fica em 20:00:00 até a volta; o broker aceita as quatro publicações (GOOD, UNCERTAIN, BAD e GOOD, com ts 20:00:00Z, 20:00:01Z, 20:00:03Z e 20:00:04Z e valueTs 20:00:00Z nas três primeiras) e entrega aos quatro assinantes; cada consumidor trata as quatro (HMI e manutenção: usa, exibe com marca, rejeita, usa; alarme: avalia, não avalia, rejeita, avalia; histórico: grava, grava com marca, grava só o evento de qualidade, grava) e descarta a reentrega do BAD, que repete o eventId | 20:00:00 78,4 Good (SourceTimestamp 20:00:00, última leitura boa 20:00:00); 20:00:01 78,4 UncertainNoCommunicationLastUsableValue (SourceTimestamp 20:00:01, última leitura boa 20:00:00); 20:00:02 78,4 UncertainNoCommunicationLastUsableValue (SourceTimestamp 20:00:02, última leitura boa 20:00:00); 20:00:03 78,4 BadCommunicationError (SourceTimestamp 20:00:03, última leitura boa 20:00:00); 20:00:04 78,4 Good (SourceTimestamp 20:00:04, última leitura boa 20:00:04); publicações: GOOD ts 20:00:00 valueTs 20:00:00, UNCERTAIN ts 20:00:01 valueTs 20:00:00, BAD ts 20:00:03 valueTs 20:00:00, GOOD ts 20:00:04 valueTs 20:00:04; PUBACK 0x00 0x00 0x00 0x00; no consumidor (GOOD, UNCERTAIN, BAD, reentrega do BAD, GOOD): alarme-t101: avalia, não avalia, rejeita, descarta, avalia; historiador: grava, grava com marca, não como medição válida, grava só o evento de qualidade, descarta, grava; hmi-linha1: usa, exibe com marca, rejeita, descarta, usa; manutencao: usa, exibe com marca, rejeita, descarta, usa | aprovado |
| T04 | filtro fabrica/linha1/+/temperatura | o filtro casa só com as duas primeiras; a temperatura do T-101 é entregue a hmi-linha1, historiador, alarme-t101 e manutencao; motor03/estado não chega a nenhum dos quatro | casam: fabrica/linha1/tanque101/temperatura, fabrica/linha1/forno02/temperatura; temperatura do T-101 entregue a alarme-t101, historiador, hmi-linha1, manutencao; motor03/estado entregue a ninguém | aprovado |
| T05 | novo assinante com RETAIN | recebe na hora as três retidas (temperatura, nível, estado), dentro da validade, e não recebe alarme (não retido); na variante, as retidas já expiraram e nada chega; se o broker não expirasse, as três chegariam com 40 s e seriam marcadas desatualizadas | às 20:00:05 recebe 3 retidas (estado, nivel, temperatura), atual; com expiração, às 20:00:40 recebe 0; sem expiração, 3, desatualizado | aprovado |
| T06 | cliente sem permissão | PUBACK 0x87 e SUBACK 0x87 (Not authorized); nada é roteado; o broker registra as duas recusas | PUBACK 0x87; SUBACK 0x87; mensagens roteadas: 0; registros de segurança: 2 | aprovado |
| T07 | escrita de setpoint autorizada | FC06 no offset 0 com valor 550; eco igual; a leitura seguinte devolve 55,0 % Good | Good; transações [['06', 0, 550, 'eco']]; leitura de volta 55,0 % Good | aprovado |
| T08 | setpoint fora da faixa | BadOutOfRange; nenhuma transação Modbus; o setpoint continua 55,0 % | BadOutOfRange; transações []; setpoint 55,0 % | aprovado |
| T09 | escrita sem permissão no OPC UA | BadUserAccessDenied e BadNotWritable; nenhuma transação Modbus | pub-t101 → T101.LevelSP: BadUserAccessDenied; hmi-linha1 → T101.Temp: BadNotWritable; transações [] | aprovado |
| T10 | ordem de palavras de TEMP_REAL | ABCD dá 78,4 °C Good; CDAB dá −107 615 456 °C, fora da faixa (UncertainEngineeringUnitsExceeded); nos três valores com palavra baixa 0000h, a troca dá números perto de zero, dentro da faixa: o teste de ordem precisa de valor com palavra baixa não nula | ABCD 78,4 °C Good; CDAB -107615456 °C UncertainEngineeringUnitsExceeded; palavra baixa 0000h trocada: -20,0 → 0,0 Good; 25,0 → 0,0 Good; 150,0 → 0,0 Good | aprovado |
| T11 | comando aceito não é bomba ligada | FC05 FF00h no offset 0, eco igual; P101.Run continua false; a HMI só considera a bomba ligada quando P101.Run = true | transações [['05', 0, 65280, 'eco']]; P101.Run = false; HMI: bomba parada | aprovado |
| T12 | duplicidade do QoS 1 | dois registros gravados (20:00:00Z e 20:00:01Z); a reentrega, que repete o eventId, é descartada; o valor igual não faz da leitura nova uma duplicata | recebidas 3; gravadas 2; descartadas 1 | aprovado |
| T13 | broker indisponível | nenhuma publicação chega; às 20:01:31Z a HMI marca a temperatura desatualizada (idade acima de 30 s); na volta, às 20:02:00Z, o pub-t101 descarta as amostras guardadas e publica uma vez temperatura (80,0 °C), nível (62,5 %) e estado (1) lidos do gateway naquele ciclo (ts 20:02:00Z, de uma leitura nova; 3 mensagens, sem a fila de 60 s); valor, ts e valueTs de cada mensagem publicada vêm de uma leitura do gateway, e a HMI volta a usar a temperatura, com 80,0 °C e ts 20:02:00Z | entregues durante a falha: 0; HMI marca desatualizado às 20:01:31; na volta publica 3 (estado 1 ts 20:02:00, nivel 62,5 ts 20:02:00, temperatura 80,0 ts 20:02:00); valor, ts e valueTs de leituras do gateway: sim; HMI na volta: usa 80,0 °C, ts 20:02:00 | aprovado |
| T14 | gateway reinicia | a sessão OPC UA da HMI e a publicação param; até a primeira leitura boa, as tags ficam BadNoCommunication; depois, Good; a HMI restabelece a sessão segura e o pub-t101 volta a publicar | sessão da HMI: encerrada → restabelecida; 20:05:20 — BadNoCommunication; 20:05:21 78,4 Good; publicação: parada → retomada | aprovado |
| T15 | certificado expirado | o canal seguro OPC UA é recusado (BadCertificateTimeInvalid) e a conexão TLS ao broker também; nada é lido nem escrito; a volta exige renovar o certificado por processo autorizado | OPC UA: BadCertificateTimeInvalid; MQTT: TLS recusado; transações: 0 | aprovado |
| T16 | payload incompatível | os três são rejeitados e isolados, com registro; nenhum vira medição | schemaVersion 2: rejeitado; unit degF: rejeitado; sem quality: rejeitado; medições aceitas: 0 | aprovado |
| T17 | movimento lateral até o CLP | todas negadas pelo FW-01 (negação por padrão); só GW-T101 → CLP-T101:502 passa (R1) | BRK-01 → CLP-T101:502 negado; GW-T101 → CLP-T101:502 permitido (R1); HIST-01 → CLP-T101:502 negado; HMI-L1 → CLP-T101:502 negado; PUB-T101 → CLP-T101:502 negado | aprovado |
| T18 | alarme com histerese | mensagens de alarme só em 75,5 (HIGH) e 72,9 (NORMAL); 74,5 não gera transição (histerese) e a amostra BAD não é avaliada | transições: 75,5 HIGH, 72,9 NORMAL; amostras não avaliadas: 1 | aprovado |
| T19 | leitura fora da faixa seguida de falha | às 20:00:01, T101.Temp fica com 151,0 e UncertainEngineeringUnitsExceeded, e a última amostra Good continua a de 20:00:00; no timeout de 20:00:02, o valor exposto volta a 78,4, com UncertainNoCommunicationLastUsableValue, e não 151,0; as três publicações são GOOD 78,4 (valueTs 20:00:00Z), UNCERTAIN 151,0 (ts e valueTs 20:00:01Z) e UNCERTAIN 78,4 (ts 20:00:02Z, valueTs 20:00:00Z); a HMI usa 78,4 e exibe com marca 151,0 e depois 78,4 | 20:00:00 78,4 Good (SourceTimestamp 20:00:00, última amostra Good 20:00:00); 20:00:01 151,0 UncertainEngineeringUnitsExceeded (SourceTimestamp 20:00:01, última amostra Good 20:00:00); 20:00:02 78,4 UncertainNoCommunicationLastUsableValue (SourceTimestamp 20:00:02, última amostra Good 20:00:00); publicações: GOOD 78,4 ts 20:00:00 valueTs 20:00:00, UNCERTAIN 151,0 ts 20:00:01 valueTs 20:00:01, UNCERTAIN 78,4 ts 20:00:02 valueTs 20:00:00; HMI: usa 78,4, exibe com marca 151,0, exibe com marca 78,4 | aprovado |

![Falha T03](evidencias/falha-T03.png)

## Como foi conferido

- O verificador lê de volta o `.drawio`, as três planilhas e os dois CSVs e confere a coerência entre eles (5 variáveis, 6 nós, 4 tópicos, 5 clientes, 9 fluxos e 8 regras de firewall), as regras do Modbus (offset, função, acesso, comprimento e ordem), do OPC UA (NodeId, AccessLevel, papéis, conversão e políticas) e do MQTT (tópicos, filtros, RETAIN, ACL e contrato), os fluxos contra o firewall e a ausência de credenciais.
- 16 requisições Modbus e 16 conversões recalculadas pelo simulador. As fórmulas entregues foram calculadas pelo próprio Excel (`testes/calculo-excel.json`), e o verificador exige que esse cálculo seja dos mesmos arquivos (SHA-256) e compara as 524 células com fórmula, uma a uma, com um cálculo independente: simulador do servidor Modbus, IEEE 754 decodificado pelo Python, conversão e faixa do dicionário OPC UA, separação de níveis do tópico. As células que precisam ter fórmula são declaradas pelo verificador, não lidas do arquivo: fórmula que some, ou que aparece onde não devia, reprova.
- 19/19 testes aprovados, com o obtido estruturado igual ao esperado e o texto do esperado igual ao da especificação.
- Casador de tópicos: 19/19 exemplos da seção 4.7 do MQTT 5.0; 4/4 versões defeituosas reprovadas (`+` em vários níveis, `#` sem o nível pai, curinga casando com `$SYS`, sem diferenciar maiúsculas); contenção de filtros conferida por força bruta (0 contenções falsas).
- Simuladores: 4/4 versões defeituosas reprovadas (gateway que congela o SourceTimestamp na última leitura boa; gateway que trata leitura fora da faixa como amostra Good; publisher que dá `ts` novo a uma amostra guardada; publisher que publica o `ts` certo com outro valor).
- Auto-auditoria: 47/47 cópias com defeitos inseridos (offset errado, FLOAT32 com comprimento 1, medição gravável, curinga em nome de tópico, alarme retido, ACL da planta inteira, fluxo broker → CLP, MQTT sem TLS, senha no README, esperado adulterado, duplicata identificada pela idade da medição, fórmula da resposta Modbus trocada por uma que devolve sempre a exceção 03, conversão com valor fixo, fórmula trocada pelo seu resultado, linha de requisição apagada, planilha alterada depois do cálculo do Excel e outros) reprovadas pela regra que o defeito testa.

## Decisões onde o deck e o gabarito divergem

- **Zona do broker:** o texto do deck e do gabarito põe o broker na integração, e duas figuras o desenham em Serviços. Ficou na Integração, para que Serviços nunca alcance o Controle e a regra do broker seja uma só (R2).
- **Nós OPC UA:** os cinco do gabarito (`LevelRaw` e `LevelSP`) mais `T101.Level`, do deck, derivado do bruto, para o tópico de nível sair em %.
- **ACL da HMI:** o gabarito sugere `fabrica/linha1/+/+`, que deixaria passar `motor03/estado`; o exercício pede temperaturas sem estados de motores, então a ACL ficou igual à assinatura `fabrica/linha1/+/temperatura`.
- **Serviço de alarmes:** o deck mostra `fabrica/#`; ficou `fabrica/linha1/tanque101/#` (menor privilégio), e `fabrica/#` virou o caso recusado do T06.
- **T03–T06:** o deck e o gabarito descrevem esses testes de jeitos diferentes; os casos cobrem as duas redações.
- **Planilhas:** os arquivos separados do gabarito e a planilha única, gerados da mesma fonte e conferidos como idênticos.
- **`schemaVersion`:** recomendado no gabarito, obrigatório aqui, para o consumidor poder recusar versão desconhecida.
- **`eventId` e `valueTs`:** o payload do deck e do gabarito tem só `ts`. Aqui `ts` segue o SourceTimestamp da OPC 10000-4 (7.11.3: em Bad ou Uncertain, o instante em que o status foi reconhecido ou a última tentativa de recuperação), `valueTs` dá a idade do valor e `eventId` identifica a publicação, para a deduplicação não confundir mudança de qualidade com reentrega.
- **Código da falha transitória:** as fontes falam só em Bad ou Uncertain. Ficou UncertainNoCommunicationLastUsableValue, que a OPC 10000-8 (7.3.2) define como o último valor com qualidade boa; UncertainLastUsableValue é o de uma origem desconfigurada, não o de comunicação perdida.
- **Versão do MQTT:** nenhuma das fontes define; adotou-se o 5.0, que devolve 0x87 (Not authorized) no PUBACK e no SUBACK e expira a retida. No 3.1.1 não há código de recusa no PUBACK nem expiração: a recusa de publicação não chega ao cliente, e a atualidade depende só do `ts` conferido pelo consumidor.

## Limites

- Endereços, namespace, tópicos, papéis e limites são didáticos; num equipamento real vêm do manual, das políticas da planta e de testes de desempenho e segurança.
- A política do servidor Modbus (offsets existentes, funções e escrita recusada em TEMP_REAL) é declarada, não lida de um equipamento. A ordem das palavras, a escala do nível e o Unit ID estão marcados como a confirmar.
- O diagrams.net e as planilhas não executam a comunicação; os simuladores do verificador reproduzem as regras documentadas, não um broker, um gateway ou um CLP reais.
