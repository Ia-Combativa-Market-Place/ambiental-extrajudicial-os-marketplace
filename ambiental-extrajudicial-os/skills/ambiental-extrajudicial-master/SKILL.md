---
name: ambiental-extrajudicial-master
description: "Conduz pedido ambiental administrativo/extrajudicial do advogado do autuado ou empreendedor não rural, da triagem à produtora pertinente e revisão obrigatória; inclui anulatória não rural após defesa feita aqui e sem ação conexa."
---

# Master ambiental extrajudicial

## Entrada e rota

Receber cliente, representado e poderes, objeto, atividade/local, ruralidade, órgão/ente, instrumento, procedimento, via/fase, auto/notificação/decisão, datas de ciência, processo administrativo, documentos técnicos, objetivo e urgência. Separar matérias e clientes em armazenamento privado externo. Fato declarado não é prova. Executar `triagem-ambiental-extrajudicial` **antes** de escolher produtora; registrar documento e fundamento de cada rota. Caso misto: uma rota e uma peça por instrumento. Não presumir instalação dos plugins irmãos.

## Qual plugin usar

| Situação | Encaminhamento |
| --- | --- |
| Imóvel rural/agropecuária, mesmo com auto federal | `agrario-adv-os` primeiro; anulatória de auto rural só em `ambiental-judicial-os`. |
| TAC com MP, inquérito civil ou ACP | `ambiental-judicial-os`, depois da primeira triagem agrária se rural. |
| TAC só com órgão ambiental, em procedimento administrativo, sem MP/ação | Este plugin se não rural. |
| Anulatória de auto não rural | Aqui só com defesa administrativa feita neste plugin, processo no dossiê e ausência comprovada de ação conexa; demais casos `ambiental-judicial-os`. |
| Crime como pedido | Fora destes plugins; separar eventual processo administrativo. |

Quando ruralidade, celebrante, inquérito/ACP, histórico da defesa ou ação conexa forem incertos, entregar apenas mapa e perguntas (`PENDENTE DE ROTA`). ACP e outros pedidos judiciais seguem ao judicial, ressalvada a anulatória específica acima.

## Produção e bloqueios

Com rota confirmada, acionar somente skill de mérito existente e pertinente: C1 dossiê/competência/nulidades/prescrição/medidas; C2 defesa, alegações, recurso, conversão ou escolha defesa/adesão; C3 licença, condicionantes ou CTF/TCFA; C4 TAC administrativo, termo ou negociação; C5 anulatória pós-defesa ou memória. Se skill não existir, declarar capacidade indisponível e entregar mapa, sem improvisar peça. Não acionar produtora pela palavra “IBAMA” sem verificar ruralidade. Anulatória requer corpus processual e documentação judicial suficientes, ainda que roteada aqui.

Usar somente normas literais de `context/` local. Artigo sem texto, remissão e tese de súmula/tema não capturada = 🟡; súmula/tema apenas número. Nunca Jusbrasil. Para cada conclusão, registrar fato, documento, melhor objeção, dispositivo/arquivo/versão, limite e pedido compatível com via/fase. Entregar cronologia com fonte de cada marco e quadro fato–prova–norma–limite. Sem ciência e rito aplicável, não fechar prazo; sem ato/base, não fixar valor; sem prova técnica, não afirmar área ou cumprimento; sem corpus crítico, não redigir peça dependente. Minuta permitida recebe `MINUTA PARA REVISÃO HUMANA`.

## Fechamento obrigatório

Executar na versão efetiva `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial` R1–R4. Após correção material, repetir controles afetados; não chamar controle recursivamente. Falha/ausência de controle = revisão não concluída, sem liberação de minuta. Fechar com achados, pendências, rota e estado `MINUTA PARA REVISÃO HUMANA`, `PENDENTE DE PROVA`, `PENDENTE DE FONTE`, `PENDENTE DE ROTA` ou `BLOQUEADO`. A revisão e decisão de uso são do advogado; não assinar ou protocolar. Sem serviço externo sem autorização específica. Suporte: luis@sbroggio.io. **Guidance only:** chamadas descritas não provam execução mecânica.
