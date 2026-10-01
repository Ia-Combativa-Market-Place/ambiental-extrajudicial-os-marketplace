---
name: anulatoria-auto-pos-defesa-ambiental
description: "Prepara anulatória judicial de auto não rural após defesa administrativa neste plugin e sem ação ambiental conexa; rejeita fazenda, CAR/PRA, TAC rural e ACP conexa."
---

# Anulatória do auto após defesa ambiental

## Qual plugin usar — decisão determinística

Aplicar `triagem-ambiental-extrajudicial` e registrar uma rota por peça. Crime como pedido fica fora dos plugins. ACP ou outro pedido judicial ambiental segue ao `ambiental-judicial-os`. Se o auto disser respeito a imóvel rural ou atividade agropecuária, a matéria administrativa vai primeiro ao `agrario-adv-os` e a **anulatória rural somente** ao `ambiental-judicial-os`, mesmo com autuação federal. Para auto **não rural**, produzir aqui apenas se a defesa administrativa foi feita neste plugin, o processo já integra seu dossiê e não existe ACP ou outra ação ambiental conexa. Se qualquer condição falhar, encaminhar ao `ambiental-judicial-os`; se histórico ou conexão forem desconhecidos, entregar só mapa e perguntas, sem duplicar minuta. TAC com MP/inquérito civil/ACP é judicial; TAC só com órgão ambiental, sem MP/ação, é extrajudicial.

## Dossiê e fontes

Receber mandato e polo do autuado, auto e anexos, processo administrativo integral, defesa e recursos, decisões e prova de ciência, localização e atividade, atos do autuante/licenciador, laudos, pedido e urgência. Ler no `context/` a Constituição (`cf-administrativo-ambiental.md`, art. 5º LIV/LV), Lei 9.605 (`lei-9605-infracoes-administrativas.md`, arts. 70–72), Decreto 6.514 (`decreto-6514-integral.md`, trecho vigente aplicável), Lei 9.784 (`lei-9784-integral.md`, arts. 26–29, 50, 53–55 e 69), LC 140 (`lc-140-integral.md`, arts. 13–17) e CPC (`cpc-integral-cax2.md`, arts. 17, 55, 300 e 319–320). Cada dispositivo só serve no alcance literal e após conferir ente, competência, fase e versão. A captura do CPC permite examinar requisitos processuais; não prova cabimento, competência concreta, prazo, tutela ou nulidade deste caso.

## Procedimento

1. Montar cronologia `ato → data → prova de ciência → resposta → situação atual`; separar alegação do cliente, fato documentado, vício demonstrável e objeção do órgão. Não criar prazo final sem ciência, calendário e regra aplicável. Para auto estadual/municipal, exigir norma e atos locais; Decreto 6.514 e Lei 9.784 não substituem rito próprio.
2. Construir matriz `pedido → fato/prova → fundamento verbatim → requisito processual → melhor objeção → lacuna`. Confirmar réu/juízo, interesse, conexão, documentos indispensáveis e eventual urgência. Competência jurisdicional e prazo da anulatória: fonte ausente no `context/`, 🟡 bloqueante para minuta; `cp-art-109.md` é do Código Penal, não da Constituição. Art. 300 do CPC exige elementos concretos; não prometer suspensão do auto ou deferimento. Analisar valor da causa e custo só com base documentada.
3. Se faltar corpus normativo do ente, processo integral, mandato, prova do vício ou requisito processual relevante, entregar apenas mapa e `PENDENTE DE FONTE/PROVA`. Minuta judicial só depois de revisão do advogado e controles finais.

## Controle

Somente texto verbatim em `context/` fundamenta; artigo sem texto = 🟡, súmula/tema só número e 🟡, nunca Jusbrasil. Dados do caso em pasta privada externa por cliente/matéria; sem protocolo ou envio automático. Suporte: luis@sbroggio.io.

Ao fechar, inclusive bloqueio e chamada direta, executar `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Registrar achados e repetir após correção; indisponibilidade impede liberar petição. Guidance only.
