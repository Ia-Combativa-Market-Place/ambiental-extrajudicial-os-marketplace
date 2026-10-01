---
name: dossie-auto-ambiental
description: "Organiza o dossiê de auto ambiental não rural do advogado do autuado, com atos, ciência, prova e lacunas; rejeita auto de fazenda, CAR/PRA e TAC rural."
---

# Dossiê do auto ambiental

## Rota e entradas

Execute antes a `triagem-ambiental-extrajudicial`. Exija objeto, atividade, local, via, órgão, polo e instrumento. Imóvel rural ou atividade agropecuária vai primeiro ao `agrario-adv-os`, mesmo com auto federal; anulatória judicial do auto rural vai somente ao `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao judicial. Para anulatória não rural, este plugin só conserva a rota se a defesa administrativa foi feita nele e não há ação ambiental conexa; caso contrário, judicial. Se um dado de rota faltar, entregue perguntas, sem diagnóstico conclusivo. Separe pedidos mistos por instrumento.

Receba procuração/identificação do autuado, auto e anexos integrais, termo de fiscalização, relatório, fotos, laudos, coordenadas, licenças e condicionantes, notificações com comprovante de ciência, defesa, manifestações, decisões, recursos, comprovantes de protocolo e estado atual do processo. Registre quem forneceu cada documento e se é cópia integral, parcial ou relato. Mantenha documentos de cliente em pasta privada externa por cliente e matéria, nunca neste repositório.

## Organização

1. Faça índice `ID → documento → emissor → data → páginas → integralidade → alegação que suporta → pendência`. Não transforme relato em prova nem silêncio do processo em inexistência de ato.
2. Monte cronologia `ato → data do ato → ciência comprovada → meio e comprovante → fase → efeito alegado → fonte`. Ciência inválida ou ausente fica 🟡; não calcule prazo final.
3. Separe fato imputado, autoria, local, tipo infracional, medida administrativa, multa, defesa e decisão. Aponte divergências entre auto, laudo, mapas e licenças, inclusive a melhor prova contrária. Proponha perguntas para obter cópia integral e peças técnicas.
4. Use `context/lei-9605-infracoes-administrativas.md`, arts. 70–72, e `context/decreto-6514-integral.md`, arts. 95–100 e 113–131, apenas no alcance literal da redação não tachada. `context/lei-9784-integral.md`, arts. 26–29, 36–38 e 50, rege processo federal, com ressalva do art. 69 para processo específico. Para auto estadual ou municipal, ato e rito local são 🟡 até capturados.
5. Entregue quadro `questão → fato → documento/página → norma local/arquivo/artigo → melhor objeção → lacuna → próxima diligência`. Encaminhe competência à `competencia-fiscalizacao-licenciamento`, vício à `nulidades-auto-processo`, prescrição à `prescricao-sancao-ambiental` e medidas à `medidas-administrativas-ambientais`; não declare resultado das produtoras sem executá-las.

## Saída e controle

Use `DOSSIÊ INCOMPLETO` ou `DOSSIÊ SUFICIENTE PARA ANÁLISE`, este último só quando os atos e a prova essenciais foram conferidos. A suficiência documental não prova procedência. Bloqueie valor sem base e ato, prazo sem ciência e rito, e conclusão técnica sem prova.

Ao final, inclusive com bloqueio, chame `guard-corpus-ambiental-extrajudicial` → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Se algum controle não existir ou não executar, registre revisão pendente e não libere peça. Guidance only. Suporte: luis@sbroggio.io.
