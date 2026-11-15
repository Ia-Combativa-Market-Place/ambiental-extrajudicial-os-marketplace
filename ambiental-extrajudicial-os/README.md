# Ambiental Extrajudicial OS

`ambiental-extrajudicial-os` · versão 0.1.1 · Luis Sbroggio · preço definido: **R$ 198**.

Plugin para o **advogado do autuado ou empreendedor não rural**. O rol aprovado contém 24 skills em seis camadas (C0–C5), com portas de instalação e master, além dos manifestos, licença, hook de mensagem e corpus local. A presença dos arquivos e o gate estrutural não comprovam uso em caso real; toda peça exige documentos do caso, fonte aplicável e revisão do advogado.

## Qual plugin usar

| Situação | Primeiro destino |
| --- | --- |
| Imóvel rural, inclusive auto federal, embargo, CAR/PRA, licenciamento agropecuário ou TAC rural administrativo | `agrario-adv-os` para a triagem e a matéria rural. **Anulatória judicial de auto rural: somente `ambiental-judicial-os`.** |
| TAC proposto pelo MP, ligado a inquérito civil ou ACP | `ambiental-judicial-os` |
| TAC apenas com órgão ambiental, em procedimento administrativo, sem MP e sem ação | `ambiental-extrajudicial-os` |
| Anulatória de auto **não rural**, após defesa administrativa feita neste plugin e sem ação ambiental conexa | `ambiental-extrajudicial-os`, após conferência do dossiê e do corpus processual |
| Anulatória não rural nos demais casos, inclusive com ação conexa | `ambiental-judicial-os` |
| ACP ou outro pedido judicial ambiental | `ambiental-judicial-os` |

O advogado deve identificar imóvel, objeto, instrumento, celebrante, procedimento, histórico da defesa e ações conexas antes de escolher a rota. Caso misto exige separar cada pedido; uma peça terá uma única rota. Se faltar documento para classificar, registre a pendência e não produza minuta. Crimes ambientais ficam fora deste produto. Encaminhamento por nome não pressupõe que outro plugin esteja instalado.

## Corpus e limites

`context/` contém cópia do corpus CAX e CAX2, índices, manifestos e marcadores históricos, incluindo a Lei 15.190/2025. Os anexos normativos foram copiados sem edição dos corpos; os índices foram adaptados para o pacote autônomo. Scripts de captura e validação não são distribuídos. Cada fundamento exige texto literal local, localizador, conferência de versão e aplicação ao caso. Artigo sem texto fica **🟡**; súmula ou tema fica apenas com número e **🟡** até fonte oficial conferida. Não usar Jusbrasil. Normas locais, decisões não capturadas e fatos do caso continuam pendentes. O hook `SessionStart` apenas exibe uma mensagem; ele não valida conteúdo jurídico.

Dados e documentos de clientes devem ficar em armazenamento privado externo, separados por cliente e matéria, fora deste repositório e do pacote distribuível. A saída depende de revisão final pelo advogado. Suporte: **suporte@iapx.pro**. Uso sujeito à [LICENCA](LICENCA).
