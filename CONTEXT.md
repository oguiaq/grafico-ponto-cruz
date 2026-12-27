# Contexto do projeto

Leia este arquivo antes de mudar o código. Ele resume o que o app é, como funciona por dentro e o que não pode quebrar.

## Resumo

- **Produto:** web app que converte imagens em gráficos de ponto cruz. Uso principal: personagens infantis com o nome de uma criança.
- **Público:** quem borda, no celular. O texto da interface é em português do Brasil, simples e sem termos técnicos.
- **Tecnologia:** HTML, CSS e JavaScript puros. Sem framework, sem build, sem dependências e sem servidor de aplicação.
- **Site:** <https://graficopontocruz.oguiaq.com>, no Cloudflare Pages (também em <https://grafico-ponto-cruz.pages.dev>; cada endereço tem o próprio `localStorage`). Cada push na `main` publica a pasta `public`, sem build. Teste antes de enviar.
- **Dependência externa:** só o Google Fonts. Sem internet, o app funciona, mas os nomes saem na letra cursiva padrão do aparelho.

## Requisitos

1. Rodar no celular e receber um PNG.
2. Escolher largura e altura, com a imagem bem encaixada no gráfico.
3. Ferramenta de remover fundo.
4. Quadradinhos destacados e grade bem visível, com relevo em cada ponto.
5. Aumentar o espaço em branco para qualquer lado, como um quadro.
6. Escrever nomes com letras cursivas e fofas, mudando cor e contorno, com tudo quadriculado.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `public/index.html` | Estrutura: cabeçalho, palco, 6 abas (`p-size`, `p-img`, `p-qua`, `p-txt`, `p-cor`, `p-lin`), editor de fundo (`#ed`) e prévia (`#dlg`). |
| `public/style.css` | Visual. As cores ficam em variáveis no `:root`, com `light-dark()`. |
| `public/app.js` | Toda a lógica, dividida por comentários `/* ---------- seção ---------- */`. |
| `server.js` | Servidor local de testes. Não é usado em produção. |

## Como a imagem vira gráfico

1. `ingest` lê a imagem. `pixelGrid` detecta pixel art ampliada e a reduz ao tamanho original. As outras imagens são reduzidas para até 800 px.
2. `mask` decide o que é fundo: remoção automática pelas bordas (`S.bg`, `S.tol`) somada às marcas manuais (`I.man`).
3. `autoCrop` recorta no personagem. `layout` calcula o tamanho em pontos.
4. `convert` gera a camada do desenho (`B`). `reduce` junta cores parecidas até o limite escolhido.
   - **Desenho:** cada ponto recebe a cor que mais aparece na sua área, para manter as bordas nítidas.
   - **Foto:** cada ponto recebe a média da sua área.
5. `compose` empilha as camadas e gera o gráfico final (`G`).
6. `paint` desenha na tela e no arquivo exportado. `sheet` monta o PNG com legenda.

As cores são comparadas em OKLab (`oklab`, `near`), com peso maior para matiz e saturação.

## Estado

| Variável | Conteúdo |
| --- | --- |
| `S` | Configurações salvas: tamanho, recorte, cores, `pad` (quadro), `texts` e aba atual. |
| `I` | Imagem aberta: pixels, máscara e marcas manuais. |
| `B` | Camada do desenho, sem quadro nem textos. |
| `G` | Gráfico final. `G.C` guarda um índice de `DMC` por ponto; `-1` é tecido vazio. |
| `edits` | Pontos pintados à mão. |
| `V` | Zoom e posição na tela. |
| `past`, `future` | Históricos de desfazer e refazer, com cópias de `S` e `edits`. |

Ordem das camadas: **desenho, textos, pintura à mão**.

### Textos

Cada item de `S.texts` tem `t` (texto), `f` (letra), `size` (altura da maiúscula em pontos), `w` (engrossar), `o` (contorno), `g` (espaço entre letras), `c` e `oc` (cores) e `x`, `y` (centro e linha de base).

`raster` desenha a letra em resolução alta e a converte em pontos. Traços finos engrossam sozinhos até caber em 1 ponto. O contorno é uma dilatação feita na própria grade.

## Regras que não podem quebrar

- **`S.W` e `S.H` são o tamanho do desenho, sem o quadro.** O total é `S.W + pad.l + pad.r` por `S.H + pad.t + pad.b`, com máximo `MAX` (300).
- **Posições de textos e de `edits` partem do canto do desenho, não do gráfico.** Por isso o quadro pode crescer sem mover nada. Use `ek(x, y)` para as chaves de `edits`.
- **Chame `hist()` antes de mudar `S` ou `edits`.** Em controles contínuos, passe uma chave, como `hist('colors')`, para juntar os passos.
- **`change()` refaz o desenho e apaga a pintura à mão. `change(true)` a mantém**, e serve para mudanças de cor.
- **Mudou só quadro ou texto?** Use `compose()` e `after()`, sem `convert()`.
- **Não mude a ordem da lista `DMC`.** Trabalhos salvos guardam os índices. Cores novas entram no fim.
- **Dados salvos precisam continuar abrindo.** Ficam no `localStorage`, na chave `ponto-cruz-1`. Se mudar o formato, aumente `S.v` e converta o antigo, como já é feito para a versão 1.
- **Remoção de fundo:** concluir com alguma mudança limpa o histórico geral, porque a máscara não faz parte dele. O editor tem o próprio desfazer.
- Texto digitado pela pessoa passa por `esc()` antes de entrar em `innerHTML`.

## Interface

- Precisa funcionar a partir de 360 px de largura, com áreas de toque de cerca de 44 px.
- Um dedo move ou edita. Dois dedos dão zoom e cancelam a pintura em andamento.
- Vermelho `#b71f33` é a cor da marca. Verifique os temas claro e escuro.
- No modo Colorido, os símbolos só aparecem com bastante zoom. No arquivo baixado eles sempre aparecem, porque a legenda depende deles.

## Como testar

Não há testes automatizados. Rode `node server.js` e confira:

1. PNG transparente, imagem com fundo liso, foto com cenário e pixel art.
2. Remoção de fundo por toque, contorno e borracha, com desfazer.
3. Quadro nos quatro lados e nome com acento e contorno.
4. Desfazer, refazer e recarregar a página sem perder o trabalho.
5. Baixar o PNG e conferir grade e legenda.

`window.__pc` expõe parte do estado no console, só para depuração.

Os gestos foram testados simulando toque no computador. Falta uma rodada completa em iPhone e Android.

## Ideias para depois

- Exportar PDF em várias páginas para impressão.
- Instalar como aplicativo e funcionar sem internet.
- Salvar vários projetos.
- Trocar uma linha da legenda por outra.
- Texto em curva.
