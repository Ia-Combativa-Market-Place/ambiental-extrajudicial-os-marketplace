---
description: "Organiza auto e processo ambiental não rural: dossiê, competência, nulidades, prescrição e medidas administrativas."
argument-hint: "[objeto, atividade, local, via, órgão, auto e documentos]"
---

# /ambiental-extrajudicial-auto

Use $ARGUMENTS para registrar o pedido e primeiro execute `triagem-ambiental-extrajudicial`. O imóvel rural/atividade agropecuária passa primeiro ao `agrario-adv-os`, inclusive auto federal; anulatória judicial de auto rural vai somente ao `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao judicial; TAC só com órgão ambiental em procedimento administrativo, sem MP nem ação, fica aqui. Anulatória de auto não rural fica aqui somente se a defesa administrativa foi feita neste plugin e não há ação ambiental conexa; nos demais casos vai ao judicial. Dado de rota incerto gera perguntas e mapa, sem peça. Separe pedidos mistos por instrumento.

Para auto administrativo não rural, use `dossie-auto-ambiental` e acione, conforme a questão documentada, `competencia-fiscalizacao-licenciamento`, `nulidades-auto-processo`, `prescricao-sancao-ambiental` e `medidas-administrativas-ambientais`. Cada skill consulta `context/` local e entrega matriz fato–prova–norma–limite; não importar fonte de outro plugin. Rito estadual/municipal, ciência ou documento faltante bloqueia prazo final e conclusão dependente. A anulatória exige corpus judicial e produtora própria.

Ao final, inclusive quando houver bloqueio, execute `guard-corpus-ambiental-extrajudicial` → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Controle indisponível significa revisão pendente, sem peça liberada. Dados do cliente ficam em pasta privada externa por matéria; sem consulta, envio ou protocolo externo por presunção. Guidance only. Suporte: luis@sbroggio.io.
