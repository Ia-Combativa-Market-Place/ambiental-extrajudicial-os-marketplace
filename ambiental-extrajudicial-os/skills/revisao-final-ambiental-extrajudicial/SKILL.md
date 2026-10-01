---
name: revisao-final-ambiental-extrajudicial
description: "Revisa R1–R4 toda entrega do plugin ambiental extrajudicial após guard de anti-alucinação e validador, inclusive saída bloqueada; exige revisão do advogado."
---

# Revisão final ambiental extrajudicial

## Entrada e regra de fechamento

Receber saída efetiva, dossiê/documentos, matriz de fontes, cálculos, pendências e resultados do `guard-corpus-ambiental-extrajudicial` (anti-alucinação) e `validador-ambiental-extrajudicial`. Se algum controle não rodou, executá-lo antes da revisão; se indisponível, registrar `REVISÃO NÃO CONCLUÍDA` e impedir liberação de minuta. Não chamar esta própria skill novamente: esta é a terceira e última etapa da cadeia. Revisar inclusive chamada direta e resposta bloqueada. Guidance only: não é decisão judicial nem substitui advogado.

## R1 — Rota, polo e instrumento

Conferir atividade/local, objeto, órgão, instrumento, procedimento e via. Imóvel rural/agropecuária vai primeiro ao `agrario-adv-os` na matéria administrativa, inclusive auto federal; anulatória rural só ao `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao judicial; TAC apenas com órgão ambiental em procedimento administrativo, sem MP/ação, fica aqui. Anulatória não rural fica aqui só com defesa feita neste plugin, processo administrativo no dossiê e ausência comprovada de ação conexa; fora disso, judicial. Crime como pedido fica fora. Em caso misto, uma rota por peça. Dúvida: bloquear minuta e pedir documentos.

## R2 — Fonte e alcance

Para cada proposição jurídica, conferir arquivo, artigo, trecho literal não tachado, versão e aplicabilidade no `context/` local. Artigo sem texto = 🟡. Súmula/tema só número e 🟡 até texto oficial capturado. Nunca Jusbrasil, memória, skill irmã ou analogia como substituto do corpus. Distinguir TAC da Lei 7.347 art. 5º §6º, termo da Lei 9.605 art. 79-A, conversão de multa e anulatória. No art. 79-A, não generalizar a regra temporal dos §§2º–3º a empreendimentos atuais. Decreto federal e Lei 9.784 não resolvem rito local. Captura do CPC não prova resultado judicial.

## R3 — Fato, prova e cronologia

Reconciliar cada fato, data de ciência, prazo, valor, custo, obrigação, poder de assinatura e laudo com documento do caso. Apontar melhor objeção e efeito de cada lacuna. Sem ciência ou norma local, não fechar prazo. Sem prova técnica, não afirmar área, viabilidade ou cumprimento. Sem assinatura/publicação/ato, não afirmar TAC ou termo eficaz. Não prometer suspensão, quitação, imunidade penal, licença ou tutela por presunção.

## R4 — Sigilo, resultado e revisão humana

Confirmar pasta privada externa por cliente/matéria, ausência de envio externo não autorizado e ausência de dados de cliente no source. Emitir quadro de achados com severidade, correção e estado: `MINUTA PARA REVISÃO HUMANA`, `PENDENTE DE PROVA`, `PENDENTE DE FONTE`, `PENDENTE DE ROTA` ou `BLOQUEADO`. Achado material bloqueia minuta até correção e repetição de guard, validador e R1–R4. Mesmo sem achados, exigir decisão e revisão do advogado antes de uso; não protocolar, assinar ou publicar. Suporte: luis@sbroggio.io.
