[![Portfólio de Yago Sanderson — UI/UX design, design visual e ilustração](images/cover.webp)](https://yagosanderson.com/?lang=pt)

[**Visitar o portfólio**](https://yagosanderson.com/?lang=pt) · [Frames do Figma](figma/README.md) · [Notas técnicas e testes](processo/README.md) · [English](README.en.md)

# Meu portfólio, do Figma ao navegador

A primeira versão da minha página inicial só deixava ver um trabalho por inteiro. As outras imagens ficavam empilhadas atrás dele. Para um portfólio que reúne interfaces, campanhas e ilustrações, a ordem do carrossel acabava decidindo qual parte do meu trabalho aparecia primeiro.

Troquei a pilha por **seis cards em diagonal**. Agora dá para escolher uma imagem logo na entrada, rolar até os destaques ou abrir a [grade completa de projetos](https://yagosanderson.com/projetos?lang=pt).

[![À esquerda, o desenho original no Figma com os cards sobrepostos. À direita, o site com os seis cards distribuídos em três colunas.](images/evolution.webp)](figma/README.md)

Desenhei as telas e os componentes no **Figma** e desenvolvi o site com o apoio do **ChatGPT**. Usei o **GitHub** para versionar as mudanças e a **Vercel** para testar as prévias e publicar o site. Este repositório documenta as decisões de design e implementação.

## Movimento que dá tempo de escolher

Queria que os cards parecessem flutuar, mas mirar em um link que se move é incômodo. A composição para quando o ponteiro entra no conjunto ou quando um dos links recebe foco pelo teclado. O título aparece no card selecionado.

A rolagem continua a cargo do navegador. Ao descer, a faixa **Sobre mim** cobre a abertura e leva à lista de **Projetos em destaque**. Ali, as imagens alternam de posição, enquanto os nomes e as categorias seguem alinhados. No fim da lista, **Ver mais projetos** abre o catálogo.

<a href="https://yagosanderson.com/?lang=pt">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/home-static.webp">
    <img src="images/home.webp" alt="Abertura com cards flutuantes, seguida pela apresentação e pela lista de destaques." width="100%">
  </picture>
</a>

## O que acontece quando não há cursor?

No Figma, desenhei o card com dois estados. Em repouso, a arte ocupa toda a área. Ao passar o mouse, um gradiente escurece a parte inferior para dar contraste ao título e às categorias. Na implementação, a tecla **Tab** também revela essas informações.

No celular, escondê-las até o toque criaria uma dúvida. O primeiro toque mostra a legenda ou abre o trabalho? Coloquei os dados **abaixo da imagem** e deixei o toque abrir o projeto.

[![A mesma página de projetos em duas colunas no computador e em uma coluna com legendas no celular.](images/catalog.webp)](https://yagosanderson.com/projetos?lang=pt)

A largura define quantas colunas cabem. O tipo de interação também influencia a legenda. Em uma tela de **1280 px** sem suporte a hover, por exemplo, as duas colunas permanecem e as legendas já aparecem. [Compare os estados do card](figma/README.md#estados-do-card) ou [veja os testes de layout](processo/README.md#testes-de-layout).

## Por que o céu é pixelado e o texto continua nítido?

Separei o cenário da interface. O **Canvas** desenha estrelas e linhas em perspectiva com um terço da largura e da altura disponíveis. O CSS amplia essa camada preservando os pixels. Os links, os títulos e os cards continuam em HTML, com foco de teclado e texto selecionável.

![Na abertura de 1440 × 900 px, a camada do cenário mede 480 × 300 px.](images/canvas.webp)

O **GSAP** coordena a entrada dos cards e o **ScrollTrigger** acompanha a rolagem. Se a pessoa prefere movimento reduzido, a abertura já aparece montada e o cenário fica estático.

## Detalhes que mudaram no navegador

| O que encontrei | O que mudei |
| --- | --- |
| Duas bordas lado a lado engrossavam a grade. Algumas imagens encobriam a moldura. | Cada divisão passou a ser desenhada por um único elemento, com 1 px reservado para o contorno. |
| Em telas largas, as linhas do cabeçalho, do conteúdo e do rodapé precisavam coincidir. | Limitei a área de leitura a 1200 px e compartilhei as margens entre as seções. |
| Um link em inglês podia chegar a alguém que prefere navegar em português. | O idioma do link vale para aquela visita. Só uma escolha manual altera a preferência salva. |

Usei **Space Grotesk** nos títulos e **Plus Jakarta Sans** nos textos longos. O sorriso do botão de contato, as estrelas e as setas repetem o desenho em pixels da abertura.

![Tipografia e paleta do site em turquesa, amarelo, cinza-claro e grafite.](images/identity.png)

[**Ver os quatro recortes do Figma**](figma/README.md) · [**Explorar a implementação em React e TypeScript, os testes e a publicação**](processo/README.md)

---

**Yago Sanderson** · [Site](https://yagosanderson.com/?lang=pt) · [LinkedIn](https://www.linkedin.com/in/yagosanderson) · [Behance](https://www.behance.net/yagosanderson)
