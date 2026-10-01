---
name: triagem-ambiental-extrajudicial
description: "Classifica pedido ambiental do advogado do autuado/empreendedor por objeto, ruralidade, instrumento, órgão e via. Exclui fazenda, CAR/PRA, TAC rural, crime e rotas judiciais; não assume que auto federal é urbano."
---

# Triagem ambiental extrajudicial

## Entrada obrigatória

Identificar cliente, representado e poderes; objeto/pedido; atividade e localização; ruralidade do imóvel; instrumento (auto, licença, embargo, TAC, termo, anulatória ou outro); órgão, celebrante e polo; procedimento, via e fase; ação/ACP ou inquérito civil conexos; defesa administrativa anterior e onde foi feita. Para cada resposta, distinguir documento, declaração e inferência. Campo desconhecido ou contraditório que decide a rota gera `PENDENTE DE ROTA`: pedir o documento e entregar só mapa, sem minuta. Separar pedidos mistos por instrumento; uma peça tem uma rota.

## Discriminador determinístico — executar nesta ordem

1. **Crime ambiental como pedido**: a pretensão penal fica fora destes plugins, mesmo se existir auto administrativo em paralelo. Separar a frente administrativa antes de prosseguir; em caso rural, a primeira triagem permanece agrária.
2. **Imóvel rural ou atividade agropecuária**: enviar primeiro ao `agrario-adv-os` para triagem, inclusive auto/embargo federal, CAR/PRA, licença agropecuária e TAC/termo rural. Se a peça pedida for anulatória judicial de auto rural, sua produção pertence **somente** ao `ambiental-judicial-os`, após a primeira rota agrária. ACP/inquérito/TAC com MP também segue ao judicial depois da primeira triagem. Não tratar órgão federal como prova de objeto urbano.
3. **ACP ou outro pedido judicial ambiental**: `ambiental-judicial-os`, exceto a anulatória específica de auto **não rural** que satisfizer o passo 4. Para TAC, aplicar o passo 5 antes de escolher produtora, preservando esta prioridade de conexão judicial.
4. **Anulatória de auto não rural**: se a defesa administrativa **foi feita neste plugin**, o processo administrativo está no dossiê e a **ausência de ação ambiental conexa foi conferida**, continuar aqui em `anulatoria-auto-pos-defesa-ambiental`. Nos demais casos comprovados, `ambiental-judicial-os`. Se histórico da defesa, dossiê ou conexão forem incertos, `PENDENTE DE ROTA`; perguntar e não duplicar minuta. Mesmo roteada aqui, a peça judicial exige corpus processual literal e revisão; roteamento sozinho não libera produção.
5. **TAC não rural**: MP como celebrante/parte, inquérito civil **ou** ACP → `ambiental-judicial-os`; somente órgão ambiental em procedimento administrativo, sem MP, inquérito civil e ação → `ambiental-extrajudicial-os`, `tac-administrativo-ambiental`. Celebrante/procedimento/conexão incertos → `PENDENTE DE ROTA`. Termo administrativo não vira TAC por semelhança do nome.
6. **Demais pedidos não rurais** em via administrativa ou extrajudicial, do lado do autuado/empreendedor → este plugin. Esfera federal usa o rito federal apenas se aplicável; esfera estadual/municipal exige norma própria, 🟡 até conferência.

## Qual plugin usar

| Pedido | Rota |
| --- | --- |
| Fazenda/imóvel rural, CAR/PRA ou TAC rural | `agrario-adv-os` primeiro; anulatória rural só em `ambiental-judicial-os`. |
| TAC com MP, inquérito civil ou ACP | `ambiental-judicial-os` após triagem agrária se rural. |
| TAC só com órgão ambiental, procedimento administrativo, sem MP/ação | Este plugin quando não rural. |
| Anulatória não rural após defesa feita aqui, sem ação conexa | Este plugin, condicionada ao corpus judicial. |
| Outra anulatória ou pedido judicial ambiental | `ambiental-judicial-os`. |

Saída: `objeto → documento → ruralidade → instrumento/procedimento → polo/via/fase → verificações → rota única → pendência/estado`. Nomear destino mesmo se plugin irmão não estiver instalado; não copiar fundamentos dele. Para chamada isolada, fechar com `guard-corpus-ambiental-extrajudicial` → `validador-ambiental-extrajudicial` → `revisao-final-ambiental-extrajudicial` sobre a saída efetiva, sem recursão. Falha ou ausência de controle impede liberação de peça. **Guidance only:** a classificação depende dos documentos do caso.
