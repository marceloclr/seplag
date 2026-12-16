# Portal de Gestão Financeira e Projetos

Portal particular para pequenos projetos de trabalho da Sistemas de Gestão Pública. Reúne os sistemas publicados no GitLab Pages, sem precisar decorar os endereços.

**Endereço:** https://marceloclr.gitlab.io/seplag/ (espelho em https://marceloclr.github.io/seplag/)

## Como funciona

- **Tela de senha** num cartão do padrão visual (Papel e Tinta, variante Marca do Governo do Ceará, o mesmo dos sistemas Emendas e Entregas MAPP, **sem** o logotipo nem o nome do Governo), com o título *Hub de Sistemas da COFIP / CAEXF* e os nomes da COFIP, da CAEXF e *Soluções de Gestão Financeira e Projetos*; erro treme com borda vermelha e acerto pulsa em verde. Desde 2026-12-16 não há terminal nem fundo animado.
- Cada sistema abre numa **aba dentro do portal** (um iframe). Ao trocar de aba, o sistema continua carregado e o trabalho em memória não se perde.
- **Início**: cartões dos sistemas com indicação de "no ar" e data da última publicação (lida do cabeçalho `Last-Modified` do Pages).
- Barra do alto: abas abertas, **Recarregar**, **Nova janela** (abre o sistema numa aba do navegador), **Sair** e tema claro/escuro.
- A busca está oculta enquanto houver poucos sistemas. Para mostrá-la, ponha `BUSCA_VISIVEL = true` no `index.html`.
- Atalhos: <kbd>Alt</kbd>+<kbd>0</kbd> volta ao início; <kbd>Alt</kbd>+<kbd>1</kbd>…<kbd>9</kbd> vai para as abas; o botão do meio do mouse fecha uma aba.
- Link direto para um sistema: `…/seplag/#/saneamento`, `…/seplag/#/sipog`, `…/seplag/#/emendas`, `…/seplag/#/mapp`, `…/seplag/#/ppaloa`.
- Versão: `V-DDMMAAAA-HHMM` no `<title>` e no canto inferior esquerdo (o direito fica com a versão do sistema aberto); a versão anterior fica como `index-DDMMAAAA-HHMM.html`.
- O tema claro é o padrão. O tema escolhido e as abas abertas ficam guardados só neste navegador (`localStorage`, chave `gfp.portal`).

## Sistemas cadastrados

| Sistema | Endereço |
|---|---|
| Saneamento de MAPPs (+ versão essencial e manual) | https://marceloclr.gitlab.io/saneamento/ |
| SIPOG — Projeção Orçamentária e Gestão Financeira | https://marceloclr.gitlab.io/sipog/ |
| Monitoramento das Emendas Federais (+ manuais) | https://marceloclr.gitlab.io/seplag-emendas/ |
| Monitoramento das Entregas MAPP (+ manuais) | https://marceloclr.gitlab.io/seplag-entregas-mapp/ |
| PPA e LOA do Ceará (PPA × LOA) | https://seplag-ppa-loa-e51979.gitlab.io/ |

## Incluir um sistema

No `index.html`, acrescente um objeto à constante `SISTEMAS`: `id`, `nome`, `sigla`, `url`, `descricao`, `etiquetas`, `cores` (duas cores: a primeira pinta o filete, o ícone e os botões do cartão), `icone` (chave de `ICONES`) e, se houver, `extras` (entradas secundárias que também abrem em aba). O sistema precisa aceitar ser aberto em frame. Os sites do GitLab Pages aceitam (não mandam X-Frame-Options).

## Visual (desde 2026-12-16)

Tokens e fontes vêm de `assets/tokens.css` e `assets/fontes.css` (cópia do padrão usado em `seplag-emendas` e `seplag-entregas-mapp`: Kanit na interface, Maitree nos textos corridos, IBM Plex Mono nos números, cores do manual de identidade do Governo do Ceará, temas claro e escuro). Cada cartão de sistema tem a cor própria só no filete do alto, no ícone e nos botões. A classe `.dica` do padrão é o balão de dicas: não use esse nome para outra coisa nesta página.
