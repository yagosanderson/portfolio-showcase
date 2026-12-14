[← Voltar ao showcase](../README.md) · [Frames do Figma](../figma/README.md) · [English](README.en.md)

# Como o portfólio funciona

Construí a interface com **React 19 e TypeScript**. O **Vite** faz a compilação, com **Tailwind CSS 4** e regras de CSS próprias para a grade, os recortes e as animações. As decisões mais importantes apareceram quando comecei a testar as telas do Figma no navegador.

## Abertura em três camadas

[![O carrossel desenhado no Figma e a composição em diagonal no site.](../images/evolution.webp)](../figma/README.md)

**Composição.** Agrupei os seis cards em três colunas. No desktop, o conjunto gira 11° no sentido anti-horário. Desloquei as colunas dentro da própria grade para manter os espaços entre elas. A largura de cada imagem responde tanto à largura quanto à altura da janela. Isso evita que um notebook com tela baixa receba o mesmo card de um monitor alto só porque os dois têm a mesma largura.

**Interação.** O GSAP controla a entrada e a flutuação. Ao mover o mouse, a composição acompanha o ponteiro de leve. Quando o cursor chega aos cards ou o foco entra pelo teclado, a flutuação pausa para facilitar a seleção. O ScrollTrigger acompanha a rolagem nativa. Quando a faixa seguinte cobre a abertura, os links ocultos saem da navegação por teclado com o atributo `inert`.

**Cenário.** O Canvas usa uma grade menor que a janela. Em uma tela de 1440 × 900 px, medi 480 × 300 px de desenho. Assim, o fundo usa 144 mil pixels, um nono da área total. O navegador amplia o resultado com as bordas dos pixels bem marcadas.

![Camada isolada do horizonte com o tamanho do Canvas e da janela.](../images/canvas.webp)

As estrelas de fundo e as linhas que convergem no horizonte ficam guardadas em uma camada auxiliar. A cada atualização, o navegador reutiliza essa base e redesenha os brilhos e as linhas horizontais do piso. A animação para quando a aba fica oculta ou a abertura sai de uso. Com movimento reduzido, o cenário já começa estático.

## Testes de layout

No [desenho da grade](../figma/projetos.webp), duas imagens de 656 px ocupam 1312 px de uma tela de 1440 px. No site, limitei o conteúdo a **1200 px** para compartilhar o alinhamento com o restante da página. As margens laterais passaram de 64 para 120 px nessa largura. Mantive a proporção de cada imagem e adaptei a posição das informações.

Conferi a página de projetos em uma compilação local no Chromium, em português e inglês. A tabela registra o que apareceu em cada configuração simulada.

| Largura da janela | Entrada | Colunas | Título e categorias |
| --- | --- | --- | --- |
| 320, 390 e 768 px | Toque | 1 | Abaixo da imagem |
| 980 px | Mouse | 1 | Abaixo da imagem |
| 981 px | Mouse | 2 | Sobre a imagem ao interagir |
| 1280 px | Toque, sem hover | 2 | Abaixo da imagem |
| 1280, 1440 e 1920 px | Mouse | 2 | Sobre a imagem ao interagir |

O teste de **1280 px** separa duas decisões que parecem uma só. A largura permite exibir dois cards, mas a pessoa ainda precisa conseguir ler os dados sem passar o mouse. Por isso a legenda também responde à capacidade de hover do dispositivo.

![Dois estados desenhados no Figma e uma captura da legenda no celular.](../images/states.webp)

### O detalhe de 1 px

Nas páginas internas, duas bordas vizinhas pareciam um traço mais pesado. Em outros pontos, imagens ocupando toda a largura cobriam o contorno. Passei a atribuir cada linha compartilhada a um único bloco e a reservar o espaço da moldura. Na grade de duas colunas, só o card da esquerda desenha a divisão central. Quando a grade passa para uma coluna, essa linha desaparece.

## Navegação e idioma

- **Teclado.** Na [grade de projetos](https://yagosanderson.com/projetos?lang=pt), use Tab até chegar a um card. O foco revela o título e as categorias. Em uma galeria aberta, as setas percorrem as mídias. Esc fecha a janela e devolve o foco ao controle que a abriu. No teste, avancei do item 4 ao 5, voltei ao 4 e confirmei a restauração do foco.
- **Links compartilhados.** O idioma indicado na URL tem prioridade. Depois vem a escolha manual salva no navegador. Se nenhum dos dois estiver disponível, o país informado pela Vercel define o idioma inicial. Brasil e Portugal recebem a versão em português. Os demais países recebem a versão em inglês. Se a consulta falha, não identifica o país ou passa de um segundo, vale o idioma do navegador. A detecção automática não grava uma preferência.
- **Um teste simples.** Escolha inglês no site, abra [esta página em português](https://yagosanderson.com/projetos?lang=pt) e depois abra [o endereço sem idioma](https://yagosanderson.com/projetos). A primeira visita respeita o link e a segunda recupera o inglês escolhido.

## Da revisão à publicação

No GitHub, separo a prévia da versão em produção. A branch `preview` gera uma URL de revisão na Vercel para conferir o layout, a navegação, os idiomas e as mídias. A publicação do domínio principal acompanha a branch `main`.

A compilação verifica os tipos, gera os arquivos do site e cria entradas HTML para as rotas internas. Assim, quem recebe um link direto pode abrir ou recarregar uma página de projeto. Também configurei prévias de compartilhamento para páginas específicas e integrei Vercel Analytics e Speed Insights.

[Voltar ao showcase](../README.md) · [Visitar o site](https://yagosanderson.com/?lang=pt)
