# Índice complementar — CAX2

Captura em 01/10/2026, diretamente de cinco páginas oficiais do Planalto, HTTP 200. Os nove anexos do CAX original foram preservados. `manifesto-captura-cax2.json` registra URLs, SHA-256 das respostas, recortes e SHA-256 dos corpos; a validação de origem conferiu o corpus complementar. Os scripts de captura e validação não integram este plugin.

| Anexo | Escopo |
| --- | --- |
| [lei-15190-integral.md](lei-15190-integral.md) | Lei 15.190/2025 integral da página compilada, inclusive promulgação de partes vetadas, alterações e revogações marcadas |
| [lei-9605-integral-cax2.md](lei-9605-integral-cax2.md) | Lei 9.605/1998 integral, inclusive art. 79-A e tipos penais |
| [lei-6938-integral-cax2.md](lei-6938-integral-cax2.md) | Lei 6.938/1981 integral, inclusive art. 17 e Anexos VIII/IX |
| [cp-art-109.md](cp-art-109.md) | Código Penal, apenas art. 109 |
| [cpc-integral-cax2.md](cpc-integral-cax2.md) | Código de Processo Civil integral |

O método é o do CAX original: HTMLParser, texto de remissões preservado, tachados representados por `~~texto~~`, UTF-8 estrito, sem normalização Unicode ou reescrita editorial. A Lei 15.190 contém o texto de 08/08/2025 e, na mesma página oficial, a promulgação de partes vetadas de 05/12/2025. As duas passagens foram mantidas na ordem da fonte. A extração da Lei 6.938 preserva os itens dos anexos, mas lineariza a tabela HTML: **não usar a associação entre coluna e valor sem conferir o quadro visual na fonte oficial**.

Permanecem 🟡: decisão da ADI 4757 (não capturada por instrução); normas locais, alterações posteriores e regulamentos de órgão não individualizados nos relatórios; classificação do fato em tipo penal concreto, efeitos processuais e prazos de caso concreto. A captura é corpus normativo, não parecer de vigência ou aplicabilidade.

`DONE-CAX2` é marcador vazio de conclusão desta captura e destes gates, sem declarar encerradas as lacunas 🟡 acima.
