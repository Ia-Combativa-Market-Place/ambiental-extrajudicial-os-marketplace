# Ambiental Extrajudicial OS — Marketplace

Apoio documental ao advogado do autuado ou empreendedor **não rural** em processo administrativo ambiental. São **24 skills e 11 comandos** para triagem, defesa, recurso, negociação, regularização e continuidade restrita da anulatória.

## Qual plugin usar — confira antes de iniciar

| Situação | Primeiro destino |
| --- | --- |
| Imóvel **rural**, inclusive auto, embargo ou TAC rural | `agrario-adv-os` primeiro; **anulatória judicial do auto rural somente no `ambiental-judicial-os`** após a triagem agrária. |
| TAC com **Ministério Público**, **inquérito civil** ou **ACP** | `ambiental-judicial-os`; no imóvel rural, começar pela triagem do `agrario-adv-os`. |
| TAC **só com o órgão ambiental**, em procedimento administrativo, sem MP e sem ação | `ambiental-extrajudicial-os` para caso não rural. |
| Anulatória de auto **não rural**, cuja defesa administrativa foi feita **neste plugin** e sem ação ambiental conexa | `ambiental-extrajudicial-os` como continuidade documentada. |
| Demais anulatórias judiciais, inclusive com ação conexa | `ambiental-judicial-os`; no imóvel rural, começar pelo `agrario-adv-os`. |

Confirme imóvel, TAC, defesa e ações conexas. Sem prova da rota: **PENDENTE DE ENQUADRAMENTO**. Peça documentos antes da minuta.

## Instalação no Cowork

No Claude Desktop, abra os plugins do Cowork, adicione o marketplace `https://github.com/Ia-Combativa-Market-Place/ambiental-extrajudicial-os-marketplace` e instale **ambiental-extrajudicial-os**. Execute `/ambiental-extrajudicial-install` para configurar e `/ambiental-extrajudicial-master` para conduzir o caso.

## Escopo, suporte e licença

O advogado confere documentos, fontes e versões antes de usar qualquer saída. O plugin não protocola, celebra TAC, obtém licença nem substitui o órgão ambiental ou a revisão profissional. Dados de clientes ficam em pasta privada por matéria, fora do repositório. Suporte: **suporte@iapx.pro**. Veja o [README do plugin](ambiental-extrajudicial-os/README.md).

Marketplace e plugin seguem a licença comercial de uso em [LICENSE](LICENSE), reproduzida em [LICENCA](ambiental-extrajudicial-os/LICENCA).
