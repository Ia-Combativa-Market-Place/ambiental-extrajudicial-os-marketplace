---
name: ctf-tcfa-ambiental
description: "Esta skill deve ser usada pelo advogado de estabelecimento urbano, industrial, comercial ou de serviços para mapear CTF e TCFA com atividade, enquadramento e cobrança documentados. Exclui imóvel rural/agropecuária, CAR/PRA e cálculo sem anexos e atos atuais."
---

# CTF e TCFA ambiental

## Rota e entrada

Chamar `triagem-ambiental-extrajudicial`. Crime como pedido → fora; ACP ou TAC com MP/inquérito civil/ACP → `ambiental-judicial-os`; TAC só com órgão ambiental, sem MP/ação → este plugin. Imóvel rural ou agropecuária → primeiro `agrario-adv-os` para CTF/TCFA administrativos, mesmo com órgão federal; anulatória de auto rural → somente judicial. Anulatória não rural cabe aqui apenas se a defesa administrativa foi feita neste plugin e não houver ação conexa; nos demais casos vai ao judicial. Instrumentos mistos são separados. Se um discriminador for incerto, só mapa e perguntas.

Identificar pessoa representada, CNPJ/CPF, cada estabelecimento e endereço, atividades efetivas por período, cadastros/declarações, porte comprovado, notificações, lançamentos/cobranças e pagamentos; não colocar esses dados reais no repositório. Pedir ato de enquadramento e regulamento atual do Ibama quando o pedido exigir categoria, valor, obrigação acessória, compensação ou prescrição concreta.

## Fonte e análise

Ler `context/lei-6938-integral-cax2.md`, art. 17 I–II e arts. 17-B a 17-Q; os Anexos VIII/IX estão capturados, mas a tabela foi linearizada: conferir quadro visual na fonte oficial, valores atualizados (inclusive remissão “Vide Lei 13.196/2015”) e atos atuais antes de enquadrar ou calcular. O art. 17 distingue os dois cadastros; art. 17-B define fato gerador da TCFA, art. 17-C remete ao Anexo VIII para sujeito passivo e art. 17-D trata cobrança por estabelecimento/Anexo IX. Existência de CTF não prova incidência ou quantia da TCFA. Ler `context/decreto-6514-integral.md`, art. 23, e `context/lei-9873-integral.md`, art. 5º: a prescrição punitiva federal da Lei 9.873 **não resolve** crédito tributário da TCFA; norma tributária e marcos do crédito são 🟡 para conclusão de prescrição. Não importar conclusão de outra skill.

1. Fazer matriz por estabelecimento e período `atividade praticada → documento → cadastro possível → item do Anexo VIII/ato atual → porte provado → hipótese de TCFA → lacuna`. Não classificar só pelo CNAE ou ramo anunciado. Verificar as atividades simultâneas, sem somar automaticamente valores de cada atividade; art. 17-D §3º determina que estabelecimento com mais de uma atividade pagará a taxa relativamente a apenas uma delas, pelo valor mais elevado.
2. Confrontar declaração cadastral, relatório do art. 17-C §1º, emissão de cobrança e pagamentos. Registrar divergências por competência e prova; ausência de documento não equivale a inadimplência confirmada.
3. Valor, multa, juros, compensação ou isenção exigem redação atual do Anexo IX, atos aplicáveis, porte, situação do estabelecimento e comprovantes. Sem todos eles, **não calcular** nem afirmar benefício. Art. 17-P diferencia taxa de fiscalização ambiental de taxa/preço de licenciamento; conferir documentos antes de considerar crédito. Art. 17-C §1º prevê relatório até 31/03, com multa do §2º; art. 17-G prevê TCFA devida no último dia útil do trimestre e recolhimento até o quinto dia útil do mês seguinte; art. 17-F lista isenções; art. 17-P permite compensação até 60%, vedada pelo §1º para taxa ou preço de licenciamento. Vigência, atos do Ibama e calendário concreto = 🟡 até checagem.
4. Para impugnação, separar obrigação cadastral, sujeição à taxa, base e fase da cobrança; produzir apenas matriz ou minuta administrativa com rito e órgão confirmados. Não converter discussão de TCFA em defesa genérica de auto ambiental nem aplicar automaticamente Lei 9.873.

## Entrega e controles

Entregar matriz por estabelecimento/período, inventário de documentos, hipótese favorável, melhor objeção e pendências 🟡. Sem conferência visual oficial dos Anexos VIII/IX capturados, atualização de valores e atos/regulamento necessários, estado `PENDENTE DE FONTE/PROVA`: sem enquadramento conclusivo, valor, prescrição, prazo final ou peça pronta. Nunca usar Jusbrasil; súmula/tema sem texto oficial: número + 🟡. Pasta privada separada por cliente/matéria, sem serviço externo não autorizado.

Fechar com `guard-corpus-ambiental-extrajudicial` (anti-alucinação: dispositivo literal não tachado, fato documentado e limites) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`, inclusive saída bloqueada, e exigir revisão humana do advogado. Registrar a execução; controle ausente ou não executado impede liberação. **Guidance only:** este arquivo não executa os controles. Suporte: luis@sbroggio.io.
