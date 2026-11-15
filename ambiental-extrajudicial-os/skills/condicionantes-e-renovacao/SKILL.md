---
name: condicionantes-e-renovacao
description: "Esta skill deve ser usada pelo advogado do empreendedor não rural para auditar condicionantes e preparar renovação de licença ambiental com prova do protocolo, validade e cumprimento. Exclui agropecuária, CAR/PRA e TAC rural."
---

# Condicionantes e renovação

## Rota e documentos

Chamar `triagem-ambiental-extrajudicial` antes do mérito. Crime como pedido sai do recorte; ACP e TAC com MP, inquérito civil ou ACP vão ao `ambiental-judicial-os`; TAC apenas com órgão ambiental, sem MP/ação, fica no extrajudicial. Imóvel rural/atividade agropecuária vai primeiro ao `agrario-adv-os` na via administrativa, ainda que haja auto federal; anulatória de auto rural pertence só ao judicial. Anulatória não rural permanece aqui apenas se a defesa administrativa foi feita neste plugin e não houver ação conexa; caso contrário vai ao judicial. Dúvida sobre rota → mapa e perguntas, sem minuta. Caso misto é separado por instrumento.

Receber licença integral e anexos, data de emissão e de ciência e validade, condicionantes e cronograma, estudos, relatórios técnicos, protocolos, pedido de renovação, comprovante de ciência, decisões, comunicações com o órgão e norma local. Sem licença e protocolo não afirmar prorrogação nem regularidade da operação.

## Âncoras e execução

Ler `context/lei-15190-integral.md`, arts. 5º–7º e 14–16, priorizando texto não tachado, e `context/lc-140-integral.md`, art. 14 §4º. `context/resolucao-conama-237-integral.md`, arts. 18–19, fornece regime histórico a confrontar com a lei, com ressalva de publicação do PDF; não transportar seus prazos sobre a Lei 15.190/2025 sem análise de vigência e hierarquia. Lei 15.190 art. 67 prevê entrada em vigor 180 dias após a publicação; as partes vetadas foram promulgadas em 05/12/2025 segundo `context/INDICE-CAX2.md`. Registrar data do ato da licença e conferir regime intertemporal; conflito com CONAMA 237 ou marco de vigência = 🟡 para revisão do advogado. A ADI 4757 indicada no art. 14 §4º da LC 140 tem resultado não capturado: 🟡. Rito, ato e prazos locais também são 🟡 até captura. Nunca usar Jusbrasil; súmula/tema sem texto oficial é apenas número + 🟡.

1. Transcrever cada condicionante do ato válido em tabela `número/texto → fase → responsável → prazo do ato → documento de cumprimento → impacto identificado → pendência`. Não transformar relatório unilateral em cumprimento aceito pelo órgão. Conferir nexo e proporcionalidade à luz da Lei 15.190 art. 14, sem concluir invalidade automática; guardar a melhor objeção do órgão e a prova técnica contrária.
2. Para renovação, apurar tipo de licença, termo de validade do documento e data do protocolo. Lei 15.190 art. 7º exige pedido com antecedência mínima de 120 dias para prorrogação automática até manifestação definitiva; verificar comprovante, contagem e atos supervenientes antes de afirmar o efeito no caso. O art. 7º §4º prevê hipótese específica de renovação automática por declaração, que depende de enquadramento por ato da autoridade e requisitos cumulativos: não presumir que todo pequeno empreendimento se enquadra. Conferir art. 6º para faixa de validade vigente, sem copiar a faixa anterior da CONAMA 237.
3. Se houver contestação de condicionante, registrar separadamente datas de emissão e ciência, fundamento técnico, pedido, recurso e decisão. Lei 15.190 art. 14 §6º: revisão fundamentada em até 30 dias da **emissão** da licença, com resposta motivada no mesmo prazo; §§7º–8º: efeito suspensivo depende de concessão da autoridade e há publicidade. Art. 16 §2º: recurso em 30 dias contra alteração da condicionante ou negativa de alteração, respondido no mesmo prazo; §3º: sobrestamento facultativo e motivado. O caput e §4º exigem motivação e contraditório para suspensão/cancelamento, mas o §5º admite suspensão cautelar sem oitiva prévia nas hipóteses dos incisos II e III quando urgente. Regra local diversa = 🟡 até conferência; não tratar licença como imutável.
4. Redigir checklist ou minuta administrativa apenas com ato, prova técnica, fase, destinatário, pedido e rito confirmado. Não aconselhar descumprimento enquanto se discute a condicionante. Encaminhar achado de auto/infração para as skills C1/C2 sem deslocar a rota.

## Saída e revisão

Entregar matriz de condicionantes, cronologia de validade/protocolo, hipóteses de renovação, objeções e pendências 🟡. Sem ato, protocolo, tipologia, prova de cumprimento ou norma local crítica: `PENDENTE DE PROVA/FONTE`, sem afirmação de licença prorrogada ou prazo final. Manter dados do cliente em pasta privada por matéria, fora do repositório, sem envio externo não autorizado.

Fechar inclusive saídas bloqueadas com `guard-corpus-ambiental-extrajudicial` (anti-alucinação: texto não tachado, ato, prova e marcação de 🟡) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`, mais revisão expressa do advogado. Registrar cada execução; controle ausente ou não executado impede liberação. **Guidance only:** não há prova de execução automática neste arquivo. Suporte: suporte@iapx.pro.
