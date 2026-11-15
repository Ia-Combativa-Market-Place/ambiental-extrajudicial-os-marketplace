---
name: prescricao-sancao-ambiental
description: "Separa prescrição punitiva, intercorrente e execução da sanção administrativa ambiental federal não rural com cronologia comprovada; rejeita CAR/PRA e TAC rural."
---

# Prescrição da sanção ambiental administrativa

## Classificação inicial

Execute `triagem-ambiental-extrajudicial`; imóvel rural e atividade agropecuária na via administrativa vão primeiro ao `agrario-adv-os`, mesmo em auto federal. Anulatória rural vai somente ao `ambiental-judicial-os`. Este exame é de sanção administrativa do autuado, não de reparação civil, TCFA tributária, crime ou prazo de recurso. Identifique ente autuante, regime e pretensão exata: apuração punitiva, paralisação intercorrente ou execução da multa definitivamente constituída. Pedidos mistos exigem trilhas separadas.

## Documentos e fontes

Receba auto, descrição de fato instantâneo/permanente/continuado com prova, atos e movimentação integral do processo, comprovantes de ciência, notificações, decisões, recursos, constituição definitiva, cobrança e eventuais causas de interrupção ou suspensão alegadas. Para cada marco, cite documento/página, emissor, data do ato e ciência. Não inferir interrupção a partir de título de andamento.

Leia `context/lei-9873-integral.md`, arts. 1º, 1º-A, 2º, 2º-A, 3º e 5º, e `context/decreto-6514-integral.md`, arts. 21–23, no texto não tachado. A Lei 9.873 regula ação punitiva federal; o art. 1º §1º trata paralisação processual e o art. 1º-A trata execução de crédito não tributário definitivamente constituído. Os arts. 2º/2º-A e 3º exigem exame dos marcos e efeitos reais, sem tratar toda diligência como interrupção ou toda pausa como suspensão. O Decreto, art. 21 §4º, preserva a obrigação de reparar o dano. O art. 23 exclui procedimentos relativos à TCFA; a Lei 9.873, art. 5º, exclui matéria tributária. Não transportar esse regime para autuação estadual/municipal sem fonte local.

Se o fato também constituir crime, `context/lei-9873-integral.md`, art. 1º §2º, e Decreto 6.514, art. 21 §3º, remetem à lei penal. `context/cp-art-109.md` contém apenas os intervalos do art. 109; exija identificação e prova do tipo penal concreto e pena abstrata em `context/lei-9605-integral-cax2.md`, além de enquadramento jurídico revisado. Sem isso, cálculo penal 🟡 bloqueado. Não converter mera notícia de crime em tipo penal provado.

## Método e saída

1. Construa três cronologias independentes: punitiva, intercorrente e executória. Marque períodos sem ato comprovado, causas alegadas e atos que podem interromper/suspender, com melhor objeção.
2. Para cada hipótese, mostre `termo inicial proposto → prova → regra literal → marco modificador → prova → cenário favorável/contrário → pendência`. Data final só após rito, ciência, calendário e marcos conferidos por advogado. Para estado/município, norma aplicável 🟡 e sem data final.
3. Não afirmar prescrição, extinção do crédito ou imprescritibilidade por analogia. Se documento ou fonte essencial faltar, entregue mapa e `PENDENTE DE PROVA/FONTE`.

Dados somente em pasta privada externa por cliente/matéria. Ao final, inclusive com bloqueio, chame `guard-corpus-ambiental-extrajudicial` → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Controle indisponível mantém revisão pendente, sem liberar peça. Guidance only. Suporte: suporte@iapx.pro.
