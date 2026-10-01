---
name: guard-corpus-ambiental-extrajudicial
description: "Guard de anti-alucinação para entregas ambientais extrajudiciais: confronta afirmações, prova, prazo, polo e rota com o caso e com texto literal do context local."
---

# Guard do corpus e anti-alucinação

Receber versão efetiva da saída, rota da triagem, documentos, matriz de alegações, fontes citadas e cálculos. Atuar antes do validador; não chamar a si próprio. Verificar cada afirmação de fato contra documento concreto e cada afirmação jurídica contra trecho **literal, não tachado** de `context/` do próprio plugin. Memória, skill irmã, `_planning`, Jusbrasil e artigo apenas nomeado não são fonte normativa. Súmula/tema: somente número e 🟡 até texto oficial capturado, sem enunciar tese.

Conferir: cliente, representação e polo do autuado/empreendedor; imóvel rural antes de qualquer outra rota; instrumento e celebrante do TAC; defesa feita neste plugin e ausência comprovada de ação conexa para anulatória não rural; via/fase; datas de ciência; órgão e norma de rito aplicável. Não presumir ausência de ACP/inquérito por falta de menção. Dividir caso misto por peça. Se a rota estiver incerta, bloquear minuta.

Para cada data/prazo, exigir ato de ciência, regra de contagem, calendário e rito do órgão. Prazo federal textual não resolve rito estadual ou municipal. Para valor, desconto, parcelamento, TCFA, área, laudo, licença, eficácia de TAC/termo ou resultado judicial, exigir documento e norma específicos. Artigo sem texto = 🟡; redação tachada/revogada ou afirmação contraditória = 🔴. A captura local não atesta vigência atual. Não inferir nulidade, prescrição, direito à conversão, tutela ou quitação.

Entregar tabela `afirmação → documento/trecho local → lacuna/contradição → selo ✅/🟡/🔴 → efeito na saída`, com bloqueio da conclusão dependente. Corrigir a versão efetiva antes de passar ao `validador-ambiental-extrajudicial` e à `revisao-final-ambiental-extrajudicial`; se a correção mudar fundamento, repetir os controles afetados. Em chamada isolada, acionar os dois controles seguintes uma vez; não criar ciclo. Sem controle disponível, registrar não executado e impedir liberação de minuta. Dados por cliente/matéria em pasta privada externa. **Guidance only:** este guard é instrução, não verificador automático.
