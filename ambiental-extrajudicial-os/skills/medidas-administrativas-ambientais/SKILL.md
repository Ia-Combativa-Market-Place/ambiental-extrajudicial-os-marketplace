---
name: medidas-administrativas-ambientais
description: "Examina apreensão, embargo/desembargo e suspensão administrativos não rurais com ato e prova; rejeita embargo de fazenda, CAR/PRA e TAC rural."
---

# Medidas administrativas ambientais não rurais

## Fronteira e entrada

Execute `triagem-ambiental-extrajudicial`. Embargo, apreensão ou suspensão ligados a imóvel rural/atividade agropecuária vão primeiro ao `agrario-adv-os`, mesmo se o autuante for federal. Anulatória judicial do auto rural vai ao `ambiental-judicial-os`; ACP e TAC de MP/inquérito civil também seguem ao judicial. Separe a impugnação da medida, a sanção, a regularização e eventual pedido judicial. Este roteiro atende advogado do autuado/empreendedor em atividade urbana, industrial, comercial ou de serviços.

Receba auto, termo próprio da medida, fundamentos, descrição e delimitação física, fotos/mapas, inventário e guarda de bens, prova técnica do risco/dano, licença e condicionantes, notificações, ciência, decisão de manutenção/levantamento e comprovantes de regularização. Se o termo ou delimitação não veio, peça cópia: ausência no dossiê não demonstra inexistência do ato.

## Exame documental e normativo

1. Classifique separadamente apreensão, embargo de obra/atividade/área, suspensão de venda/fabricação, suspensão parcial/total, destruição/inutilização e demolição. Consulte `context/decreto-6514-integral.md`, arts. 101–112, e `context/lei-9605-infracoes-administrativas.md`, art. 72 IV–IX, no texto não tachado. Art. 101 §2º do Decreto exige formulário próprio com motivos e dispositivos; confronte com o termo real. O art. 108 restringe embargo ao local do ilícito descrito; teste delimitação e prova antes de alegar excesso.
2. Distinga medida administrativa imediata, sanção após processo e providência de regularização. Não presumir que pagamento da multa levanta embargo, devolve bem ou extingue obrigação de reparar. Desembargo requer fundamento, prova de cessação/correção e procedimento do órgão. Norma estadual/municipal de medidas e rito é 🟡 até capturada; o Decreto 6.514 não se aplica automaticamente ao órgão local.
3. Para apreensão e destinação, examine arts. 102–107 conforme espécie de bem, guarda, risco e atos de destinação. Para suspensão, arts. 109–110; para demolição, art. 112 com seus requisitos específicos. `ADPF 640 🟡`: o corpus só contém remissão no Decreto, arts. 101–103; não atribua tese, alcance ou efeito sem decisão oficial capturada.
4. Monte matriz `medida → termo/página → área/bem/atividade → motivo e prova → dispositivo local → limite → vício/objeção → correção/diligência`. Peça técnico responsável quando a premissa depender de georreferenciamento, risco, dano ou recuperação. Alegação do cliente e laudo não se confundem.

## Entrega e controle

Entregue mapa de manutenção, revisão ou levantamento possível com melhor objeção do órgão e lacunas. Não redija pedido conclusivo nem anuncie desembargo, restituição ou suspensão obtidos sem ato, prova e rito aplicável. Valor e prazo final exigem base, ciência e norma do órgão. Guarde dados só em pasta privada externa por cliente/matéria.

Ao final, inclusive com bloqueio, chame `guard-corpus-ambiental-extrajudicial` → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Controle indisponível mantém revisão pendente, sem peça liberada. Guidance only. Suporte: suporte@iapx.pro.
