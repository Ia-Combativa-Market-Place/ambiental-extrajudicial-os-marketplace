---
name: tac-administrativo-ambiental
description: "Audita e negocia TAC com órgão ambiental em procedimento administrativo não rural, sem MP, inquérito civil ou ACP; rejeita TAC rural, CAR/PRA e ação judicial."
---

# TAC administrativo ambiental

## Qual plugin usar — triagem obrigatória

Antes de qualquer minuta, identificar imóvel/atividade, instrumento, celebrante, procedimento, via e ações conexas com documentos. Imóvel rural ou atividade agropecuária vai primeiro ao `agrario-adv-os` para a parte administrativa/extrajudicial, inclusive auto federal; anulatória de auto rural vai somente ao `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao `ambiental-judicial-os`. TAC apenas com órgão ambiental em procedimento administrativo, sem MP, inquérito civil nem ação, fica aqui.  Anulatória não rural só fica aqui com defesa administrativa feita neste plugin, dossiê completo e ausência conferida de ação ambiental conexa; nos demais casos vai ao judicial e, se incerto, `PENDENTE DE ROTA`. Celebrante ou procedimento incerto: somente mapa e perguntas. Caso misto: separar instrumentos e registrar uma rota por peça. Crime como pedido fica fora destes plugins.

## Entrada e fontes

Receber proposta integral, identificação e competência do órgão, processo administrativo, poderes de quem assina, auto/licença/condicionantes, fatos e provas técnicas, obrigações, cronograma, cominações, valores e comunicações. Ler `context/lei-7347-tac.md`, art. 5º §6º: somente o texto capturado sobre compromisso tomado por órgão público legitimado e título executivo. Conferir a legitimação concreta e a norma do órgão; o dispositivo isolado não prova poderes, rito, homologação ou efeitos no processo sancionador. Se o instrumento for termo do art. 79-A da Lei 9.605, usar `termo-compromisso-ambiental`; não trocar os nomes por conveniência. Não importar rito do MP ou de outro plugin.

## Procedimento

1. Montar matriz `cláusula → fato e prova → obrigação mensurável → responsável → prazo e marco → custo documentado → fundamento literal → objeção/ajuste`. Conferir viabilidade técnica, assinatura, fiscalização e consequência de descumprimento com o instrumento e o ato do órgão.
2. Distinguir proposta, contraproposta e termo assinado. Não afirmar título, quitação, suspensão de multa, licença, imunidade penal ou encerramento do processo antes do ato/documento aplicável. CPC `context/cpc-integral-cax2.md`, arts. 783–784, só auxilia a examinar certeza, liquidez, exigibilidade e título; execução concreta depende de análise própria.
3. Para prazo estadual ou municipal, exigir norma e ato locais: prazo federal não se transplanta. Percentual, custo ou medida técnica sem base documental = 🟡.

## Entrega e controle

Entregar auditoria ou contraproposta para revisão do advogado, com matriz, objeção mais forte, pendências e estado `MINUTA PARA REVISÃO HUMANA`, `PENDENTE DE FONTE`, `PENDENTE DE PROVA` ou `BLOQUEADO`. Somente texto verbatim em `context/` pode fundamentar; artigo sem texto = 🟡, súmula/tema apenas número e 🟡, nunca Jusbrasil. Dados do caso ficam em pasta privada externa por cliente/matéria; sem envio externo ou assinatura automática. Suporte: suporte@iapx.pro.

Ao fechar, inclusive saída bloqueada e chamada direta, executar `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Registrar achados e repetir após correção; controle indisponível impede liberar minuta. Guidance only.
