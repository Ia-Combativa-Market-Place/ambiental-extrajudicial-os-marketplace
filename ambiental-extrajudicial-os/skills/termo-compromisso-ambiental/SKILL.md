---
name: termo-compromisso-ambiental
description: "Examina termo administrativo do art. 79-A da Lei 9.605 para empreendimento não rural; rejeita fazenda, CAR/PRA, TAC com MP e ACP."
---

# Termo de compromisso ambiental

## Qual plugin usar — triagem obrigatória

Identificar imóvel/atividade, instrumento, órgão, procedimento, via e ações conexas. Imóvel rural ou agropecuária vai primeiro ao `agrario-adv-os` na via administrativa; anulatória do auto rural vai somente ao `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao `ambiental-judicial-os`. TAC só com órgão ambiental, sem MP nem ação, permanece no `ambiental-extrajudicial-os`, pela skill `tac-administrativo-ambiental`. Não presumir que todo termo administrativo é TAC.  Anulatória não rural só fica aqui com defesa administrativa feita neste plugin, dossiê completo e ausência conferida de ação ambiental conexa; nos demais casos vai ao judicial e, se incerto, `PENDENTE DE ROTA`. Dúvida sobre celebrante, procedimento ou conexão: mapa e perguntas, sem minuta.

## Fonte e exame

Ler `context/lei-9605-integral-cax2.md`, art. 79-A caput e §§1º–8º na redação **não tachada**. O caput trata de órgão ambiental do SISNAMA e termo de compromisso para correções da atividade; o §1º especifica elementos do instrumento, incluindo partes, vigência, objeto, investimento, metas trimestrais, multas, rescisão e foro. Conferir, item por item, o texto literal, a versão, a competência do órgão, a finalidade de correção e os fatos do empreendimento. Os §§2º–3º se referem expressamente a empreendimentos em curso até 30/03/1998 e requerimento até 31/12/1998: **não generalizar** a suspensão de sanções do §3º a termo atual. O §4º não impede execução de multas anteriores; §8º condiciona eficácia à publicação do extrato. Exigir prova de assinatura e publicação antes de afirmar celebração ou eficácia.

Receber licença, exigência administrativa, relatório técnico, minuta, processo, cronograma, orçamento, mandato e histórico de sanções. Produzir matriz `exigência → correção → prova técnica → cláusula → prazo/etapa → custo comprovado → norma/ato → risco`. Auditar art. 79-A §1º II (vigência de 90 dias a 3 anos, prorrogável por igual período) e V (multa contratual não superior ao investimento previsto), §5º (rescisão de pleno direito por descumprimento, ressalvados caso fortuito ou força maior), §6º (assinatura em até 90 dias do requerimento) e §7º (indeferimento do plano se faltarem informações de viabilidade técnica e jurídica). Aplicar esses marcos ao caso só após cotejo literal, ato do órgão e cálculo documentado. Exigências estaduais/municipais, legitimidade concreta, programa do órgão e efeitos além do texto capturado são 🟡. Não prometer licença, quitação, suspensão geral, benefício penal ou conversão de multa. Conversão tem trilha própria.

## Saída e controle

Entregar checklist ou minuta para revisão humana, marcando lacunas de fonte/prova e cláusulas inexequíveis. Só texto verbatim em `context/` fundamenta; artigo sem texto = 🟡, súmula/tema só número e 🟡, nunca Jusbrasil. Guardar caso em pasta privada externa por cliente/matéria; sem assinatura, protocolo ou envio externo automático. Suporte: suporte@iapx.pro.

Ao fechar, inclusive bloqueio e chamada direta, executar `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Registrar achados, corrigir e repetir; indisponibilidade impede liberar minuta. Guidance only.
