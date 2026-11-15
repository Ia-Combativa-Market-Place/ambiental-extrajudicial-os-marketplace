---
name: negociacao-regularizacao-ambiental
description: "Organiza negociação administrativa de regularização ambiental urbana, industrial, comercial ou de serviços; exclui imóvel rural, CAR/PRA, TAC com MP e ACP."
---

# Negociação de regularização ambiental

## Qual plugin usar — triagem obrigatória

Confirmar objeto, atividade/local, instrumento, órgão, polo, via e procedimento. Parte administrativa/extrajudicial de imóvel rural ou agropecuária vai primeiro ao `agrario-adv-os`, mesmo com autuação federal; anulatória rural, somente ao `ambiental-judicial-os`. MP, inquérito civil ou ACP vinculados a TAC vão ao `ambiental-judicial-os`; TAC só com órgão ambiental em procedimento administrativo sem MP/ação fica aqui. Crime como pedido fica fora. Caso misto: separar por instrumento.  Anulatória não rural só fica aqui com defesa administrativa feita neste plugin, dossiê completo e ausência conferida de ação ambiental conexa; nos demais casos vai ao judicial e, se incerto, `PENDENTE DE ROTA`. Incerteza de rota: só mapa e perguntas.

## Trabalho permitido

Receber auto e processo integral, exigências, licenças, condicionantes, notificações, ciência, laudo, capacidade de execução comprovada, proposta recebida e poderes do representante. Distinguir defesa, adesão, conversão de multa, TAC administrativo e termo do art. 79-A; cada um tem pressupostos e efeitos próprios. Usar `context/lei-9605-infracoes-administrativas.md` arts. 70–72, `context/decreto-6514-integral.md` arts. 95–112 e 139–148, `context/lei-9784-integral.md` arts. 2º, 50 e 53–55, e `context/lei-15190-integral.md` apenas no alcance literal pertinente ao licenciamento. Conferir versão não tachada e norma do ente; decreto federal não fornece rito estadual/municipal.

Montar opções em quadro `objetivo → via/instrumento → prazo e ciência comprovados → prova → obrigação → custo documentado → efeito expressamente previsto → risco/objeção → próxima decisão do advogado`. Não tratar proposta como acordo, nem acordo como licença. Não inventar desconto, percentual, parcelamento, suspensão automática, impacto no auto ou custo técnico. Se faltar regra do órgão, ato, documento de ciência ou prova técnica, marcar 🟡 e manter só roteiro de negociação. Encaminhar a minuta específica à skill `tac-administrativo-ambiental` ou `termo-compromisso-ambiental` quando couber.

## Saída e controle

Entregar pauta de negociação, matriz de opções e contraproposta condicional para revisão humana, com estado e pendências. Somente verbatim de `context/` sustenta norma; artigo sem texto = 🟡, súmula/tema só número e 🟡, nunca Jusbrasil. Salvar caso em pasta privada externa por cliente/matéria; não contatar órgão ou serviço externo automaticamente. Suporte: suporte@iapx.pro.

Ao fechar, inclusive saída bloqueada e chamada direta, executar `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Registrar achados e repetir após correção; controle indisponível impede liberar contraproposta. Guidance only.
