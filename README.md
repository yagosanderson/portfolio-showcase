[![Portfólio de Yago Sanderson — UI/UX design, design visual e ilustração](images/cover.webp)](https://yagosanderson.com/?lang=pt)

[**Visitar o site**](https://yagosanderson.com/?lang=pt) · [Projetos](https://yagosanderson.com/projetos?lang=pt) · [English](README.en.md)

# Um portfólio em cards

Queria reunir interfaces, campanhas e ilustrações na mesma página sem perder a identidade de cada trabalho. Organizei os projetos em cards que flutuam sobre um horizonte de pixels. Você pode abrir o que chamar sua atenção ou ir direto para a galeria.

Na página inicial, os cards param de flutuar quando você passa o mouse sobre um deles ou o seleciona com a tecla Tab. O título aparece sobre a imagem. Ao rolar a página, você encontra minha apresentação e uma seleção de trabalhos.

<a href="https://yagosanderson.com/?lang=pt">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/home-static.webp">
    <img src="images/home.webp" alt="Cards flutuando na página inicial e rolagem até minha apresentação e os destaques." width="100%">
  </picture>
</a>

## A página de projetos no computador e no celular

Na [página de projetos](https://yagosanderson.com/projetos?lang=pt), organizei os cards em duas colunas. No computador, o título e as categorias aparecem ao passar o mouse ou navegar com o teclado. No celular, os cards ficam em uma única coluna, com as informações logo abaixo de cada imagem.

[![Grade de projetos em duas colunas no computador e em uma coluna com legendas no celular.](images/catalog.webp)](https://yagosanderson.com/projetos?lang=pt)

## Por trás da interface

Desenhei o portfólio no **Figma**. Usei **Space Grotesk** nos títulos e **Plus Jakarta Sans** nos textos dos projetos. Os pixels da abertura voltam nas estrelas, nas setas de navegação e no sorriso que abre o formulário de contato.

![Space Grotesk e Plus Jakarta Sans com a paleta do portfólio em turquesa, amarelo, cinza-claro e grafite.](images/identity.png)

O site mantém o idioma escolhido entre as páginas e respeita a preferência de movimento reduzido. Na galeria, as setas do teclado percorrem as imagens e a tecla Esc leva você de volta ao ponto de leitura.

A implementação usa React, TypeScript, Vite e Tailwind CSS, com GSAP para as transições da abertura e Canvas para o céu e o piso em perspectiva. A publicação é feita na Vercel.

---

**Yago Sanderson** · [Site](https://yagosanderson.com/?lang=pt) · [LinkedIn](https://www.linkedin.com/in/yagosanderson) · [Behance](https://www.behance.net/yagosanderson)
