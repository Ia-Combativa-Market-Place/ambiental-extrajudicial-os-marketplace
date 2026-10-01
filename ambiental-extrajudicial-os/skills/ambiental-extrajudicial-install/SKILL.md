---
name: ambiental-extrajudicial-install
description: "Configura o primeiro uso do ambiental-extrajudicial-os para advogado do autuado ou empreendedor não rural. Prepara armazenamento privado e preferências sem receber dossiê nem decidir rota de caso."
---

# Instalação do Ambiental Extrajudicial OS

## Pasta privada e escolhas

Pedir caminho privado externo ao source, ao AIOX compartilhado e a repositórios compartilhados. Confirmar acesso e autorização antes de criar qualquer arquivo; separar cliente e matéria. Não procurar, copiar ou mover documentos existentes. Sem caminho e acesso comprovados, apresentar o plano na conversa e marcar persistência pendente. Não salvar dado de cliente neste plugin nem transmitir a serviço externo.

Perguntar uma escolha fechada por vez, com botões quando a interface permitir; sem botões, oferecer opções numeradas. Texto livre para identificação e caminho. Colher: (1) pasta privada; (2) atuação inicial — autuação/defesa administrativa, licença/condicionantes, TAC/termo com órgão ambiental, ou a definir; (3) esfera conhecida — federal, estadual, municipal, ou incerta; (4) tom — objetivo, didático ou técnico. Escolhas são preferências, não prova de competência, prazo ou cabimento. Não pedir autos na instalação. Perfil admitido: advogado do autuado/empreendedor; verificar cliente, representação e poderes de novo em cada caso.

Resumir e oferecer **Confirmar**, **Corrigir** ou **Não salvar**. Se confirmado, ler eventual configuração anterior na pasta privada e reconciliar antes de gravar apenas preferências necessárias; informar o arquivo gravado ou que nada foi persistido. Não instalar conector nem criar caso fictício.

## Qual plugin usar

| Situação | Primeira rota e destino da peça |
| --- | --- |
| Imóvel rural ou atividade agropecuária | Primeiro `agrario-adv-os`, inclusive auto federal e TAC rural. Anulatória de auto rural: peça somente em `ambiental-judicial-os`. |
| TAC com MP, inquérito civil ou ACP | `ambiental-judicial-os`, respeitada a primeira triagem agrária se rural. |
| TAC só com órgão ambiental, sem MP, inquérito civil ou ação | `ambiental-extrajudicial-os` se não rural. |
| Anulatória não rural | Aqui somente se a defesa administrativa foi feita neste plugin e não há ação ambiental conexa; demais casos em `ambiental-judicial-os`. |

Esta skill instala preferências e não produz conteúdo jurídico; por isso não passa por guard → validador → revisão. O primeiro caso entra pelo master e pelos controles finais. Sem prova da classificação, usar `/ambiental-extrajudicial-master` para perguntas, não iniciar peça. Apresentar esse comando com exemplo sem dados reais. Suporte: luis@sbroggio.io. **Guidance only:** instalar preferências não valida rota ou conteúdo jurídico.
