# Índice — CAX · ambiental extrajudicial

Captura literal em 01/10/2026, exclusivamente de oito páginas do Planalto e um PDF oficial do CONAMA/MMA, todos com HTTP 200. Nenhum agregador foi usado. Cada anexo registra fonte, URL, data, decodificação, SHA-256 e método; `manifesto-captura.json` registra o escopo e os hashes dos corpos. Esta lane cobre defesa e atuação administrativa ambiental fora do rural; o texto legal pode conter referências rurais preservadas por integridade do diploma.

## Anexos

| Anexo | Escopo | Caracteres do corpo |
| --- | --- | ---: |
| [cf-administrativo-ambiental.md](cf-administrativo-ambiental.md) | CF art. 5º LIV/LV; art. 23 VI/VII; art. 225 integral | 4201 |
| [lei-9605-infracoes-administrativas.md](lei-9605-infracoes-administrativas.md) | Arts. 2º–4º e 70–76 integrais | 6820 |
| [decreto-6514-integral.md](decreto-6514-integral.md) | Decreto nº 6.514/2008 integral, página compilada com redações antigas tachadas | 202617 |
| [lei-9784-integral.md](lei-9784-integral.md) | Lei nº 9.784/1999 integral | 32939 |
| [lei-9873-integral.md](lei-9873-integral.md) | Lei nº 9.873/1999 integral | 4794 |
| [lc-140-integral.md](lc-140-integral.md) | Lei Complementar nº 140/2011 integral | 24062 |
| [lei-6938-competencias-tcfa.md](lei-6938-competencias-tcfa.md) | Arts. 6º, 9º–10 e 17-B a 17-Q, inclusive intercalares existentes | 20697 |
| [resolucao-conama-237-integral.md](resolucao-conama-237-integral.md) | Resolução CONAMA nº 237/1997 integral, arts. 1º–21 e Anexo 1 | 26286 |
| [lei-7347-tac.md](lei-7347-tac.md) | Art. 5º, § 6º, somente | 272 |

## Método e limites

- A captura original baixou diretamente as fontes oficiais ou aceitou snapshots brutos locais. Ela reutilizou o extrator HTMLParser da lane judicial: remove marcação e navegação, decodifica entidades, conserva o texto de remissões e representa tachados HTML por `~~texto~~`. O Decreto usa a página `d6514.htm`, que preserva redações antigas tachadas; `d6514compilado.htm` não as apresenta no mesmo grau de detalhe. O corpo do Decreto conserva 382 parágrafos com tachados.
- A Resolução CONAMA foi extraída da camada textual do PDF oficial com `pdftotext -layout`, sem OCR. Foram removidos apenas cabeçalhos e rodapés repetidos da coletânea e espaços de margem. Hifens, quebras de linha e notas da publicação foram preservados; não se reconstruiu a redação editorialmente. A fonte traz a ressalva de que o PDF não substitui o DOU.
- O art. 17-K da Lei nº 6.938/1981 não aparece na página oficial. Os arts. 9º-A a 9º-C constam entre 9º e 10 e foram incluídos. A inclusão desses dispositivos não amplia a atuação do plugin ao rural.
- Não houve normalização Unicode NFC/NFD, resumo, paráfrase ou correção editorial. A saída é UTF-8 estrito. Os hashes descrevem este snapshot; nova consulta pode retornar bytes diferentes.
- A captura não equivale a parecer de vigência ou aplicabilidade em caso concreto. A Resolução 237 consta como texto de coletânea oficial e deve ser confrontada com normas supervenientes antes do uso em peça.

## Validação do pacote

Os anexos normativos e manifestos foram copiados para este pacote sem editar seus corpos. Os scripts de captura e validação não integram o plugin. Os marcadores `DONE` e `DONE-CAX2` registram a validação histórica da captura; não substituem conferência de vigência ou aplicação ao caso.
