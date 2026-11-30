# Programa Ladder — PLC Simulator Online

- **Arquivo:** [`tp11-celula.json`](tp11-celula.json) (exportação nativa do PLC Simulator Online), versão v1.0.0.
  SHA-256 em `../backup_manifest.md`.
- **Link público (abre sem login):** https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK — gerado em 29/11/2026 pela
  conta do Marcelo; conferido numa sessão anônima: estrutura, comentários e valores iniciais idênticos ao
  `tp11-celula.json` (o documento gravado na plataforma também), e a comparação distingue os 12 mutantes.
  Compartilhar grava um retrato: mudanças futuras no programa exigem um link novo.
- **Como abrir pelo arquivo:** em https://app.plcsimulator.online, ícone de abrir projeto → escolher
  `tp11-celula.json` → ligar a simulação. As entradas começam no estado normal (E0_OK, G1_OK, STOP_OK, B2 e HMI_OK em
  1; modo manual).
- **Como demonstrar o ciclo:** HMI_AUTO = 1 → START (1 e 0) → B1 = 1 (avanço) → B1 = 0, B2 = 0 → B3 = 1 (retorno) →
  B3 = 0 → B2 = 1 (peça contada, transporte de novo). Abrir G1 em qualquer etapa: tudo para e ALM_SAFE trava; fechar
  G1, HMI_RESET (1 e 0), START.
- **Descrição de cada rung:** [`rungs.md`](rungs.md) (33 rungs, na ordem de execução, com o requisito atendido).

Estrutura: permissivo e alarmes (S1–F1) → partida, marcha e manual (P1–P3) → transições calculadas a partir das
etapas do início da varredura (TR01–TR31) → disparos (D01–D00) → saídas, uma bobina cada, com SAFE e ¬FAULT em série
(O1–O3) → comunicação, contadores, etapa X0 e inicialização no último rung (C1–IN).
