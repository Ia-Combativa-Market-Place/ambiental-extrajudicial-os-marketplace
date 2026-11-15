---
name: memoria-caso-ambiental-extrajudicial
description: "Mantém cronologia e pendências de um caso ambiental administrativo não rural em armazenamento privado por matéria; registra rota judicial ou agrária quando cabível."
---

# Memória privada do caso ambiental extrajudicial

## Limite e rota

Usar apenas com pasta privada externa ao repositório, separada por cliente e matéria. Não gravar nomes, documentos, pareceres ou credenciais no source, `MEMORY.md` do plugin, Brain ou repositório compartilhado. Identificar objeto, atividade/local, instrumento, órgão, polo e via. Imóvel rural/agropecuária entra primeiro no `agrario-adv-os` para via administrativa; anulatória rural só no `ambiental-judicial-os`. TAC com MP, inquérito civil ou ACP vai ao judicial; TAC apenas com órgão ambiental sem MP/ação fica aqui. Anulatória não rural só permanece aqui se defesa feita neste plugin, dossiê administrativo presente e nenhuma ação conexa; caso contrário, judicial. Se a rota não estiver comprovada, registrar `ROTA PENDENTE` e perguntas, sem peça.

## Registro mínimo

Manter identificação interna da matéria, representação e mandato; localização e atividade; instrumento, órgão/ente, via e fase; índice de documentos com origem, data, versão e caminho privado; linha do tempo com ciência comprovada; fatos alegados versus comprovados; decisões do advogado; rota por peça; matriz `fato → prova → norma em context/ → limite`; pendências 🟡, próximos atos e responsável. Para cada alteração, registrar data, autor e base documental. Versões antigas não são apagadas silenciosamente. Não transformar nota do modelo em fato, decisão oficial ou regra jurídica.

Antes de atualizar, conferir se o documento existe e se pertence à matéria correta; evitar misturar clientes. Documentos ausentes são solicitados, jamais reconstruídos por memória. Prazo sem ciência, norma do órgão e calendário fica `A CONFERIR`. Se houver mudança de rota, marcar minutas antigas como não utilizáveis e avisar o advogado responsável. Nenhuma transmissão externa ou sincronização de dados de cliente sem autorização específica.

## Saída e controle

Entregar resumo do estado e lista de pendências sem expor dados de outra matéria. Somente texto verbatim em `context/` sustenta norma; artigo sem texto = 🟡, súmula/tema apenas número e 🟡, nunca Jusbrasil. Suporte: suporte@iapx.pro.

Ao fechar, inclusive registro incompleto e chamada direta, executar `guard-corpus-ambiental-extrajudicial` (anti-alucinação) → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial`. Registrar controles realmente executados e achados; se indisponíveis, manter estado pendente e não liberar peça. Guidance only.
