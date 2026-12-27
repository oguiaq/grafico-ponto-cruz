<div align="center">

<img src="public/icon.svg" width="72" alt="">

# Gráfico de ponto cruz

**Transforme qualquer imagem em gráfico de ponto cruz, direto no celular.**

Abra um PNG, escolha o tamanho, escreva o nome da criança e baixe o gráfico com a lista de linhas DMC.

### [Abrir o app](https://graficopontocruz.oguiaq.com)

</div>

<table>
<tr>
<td align="center"><img src="docs/texto.jpg" width="200" alt="Gráfico de um gatinho com o nome Ana embaixo"><br><b>Nomes</b></td>
<td align="center"><img src="docs/quadro.jpg" width="200" alt="Quadro com alças para aumentar cada lado"><br><b>Quadro</b></td>
<td align="center"><img src="docs/fundo.jpg" width="200" alt="Editor de remover fundo"><br><b>Remover fundo</b></td>
<td align="center"><img src="docs/bordado.jpg" width="200" alt="Prévia do bordado e lista de linhas"><br><b>Bordado e linhas</b></td>
</tr>
</table>

## O que ele faz

| Recurso | Como funciona |
| --- | --- |
| **Encaixe** | Corta as sobras em volta do personagem. Em pixel art, cada pixel pode virar exatamente 1 ponto. |
| **Tamanho** | Largura e altura em pontos, com a medida final em centímetros para Aida 11, 14, 16 ou 18. |
| **Remover fundo** | Automático, por toque, contornando com o dedo, ou com borracha e restaurar. |
| **Quadro** | Espaço em branco em cima, embaixo, à esquerda e à direita, arrastando ou digitando. |
| **Nomes** | 18 letras, com cor, contorno de 0 a 8 pontos, grossura e espaçamento. |
| **Cores** | De 2 a 40 cores no desenho, convertidas para as linhas DMC mais próximas. |
| **Visualização** | Colorido, só símbolos ou prévia do bordado, com linhas grossas de 10 em 10. |
| **Retoques** | Pintar e apagar pontos, desfazer e refazer. |
| **Exportar** | PNG com gráfico, numeração, setas do centro e legenda. |

As imagens são processadas no próprio aparelho e não são enviadas para nenhum servidor. A única conexão externa do app é com o Google Fonts, para carregar as letras.

## Como usar

1. Toque em **Abrir imagem** e escolha um PNG ou JPG.
2. Se a imagem tiver fundo, toque em **Remover fundo**.
3. Em **Tamanho**, escolha quantos pontos o desenho terá.
4. Em **Texto**, escreva o nome. Arraste para mudar de lugar.
5. Em **Quadro**, ajuste o espaço em branco de cada lado.
6. Deixe a pintura à mão por último: mudar o tamanho ou o recorte refaz o desenho e apaga esses pontos.
7. Toque em **Baixar**.

## Rodar no computador

Precisa apenas do [Node.js](https://nodejs.org). Não há nada para instalar nem compilar.

```bash
node server.js
```

Abra <http://localhost:8792>.

Para testar no celular, use o IP do computador no Wi-Fi:

```powershell
$env:HOST = "192.168.0.10"; node server.js
```

```bash
HOST=192.168.0.10 node server.js
```

Depois abra `http://192.168.0.10:8792` no celular, na mesma rede.

## Colocar no ar

O site está no **Cloudflare Pages**, em <https://graficopontocruz.oguiaq.com>. Cada push na branch `main` publica uma nova versão.

Para publicar em outra conta:

1. Crie um projeto no Cloudflare Pages a partir deste repositório.
2. Deixe o comando de build vazio.
3. Em diretório de saída, coloque `public`.

É um site estático, então qualquer hospedagem que sirva a pasta `public` funciona.

## Estrutura

```text
public/
  index.html   página
  style.css    visual, com tema claro e escuro
  app.js       conversão, editor e exportação
  icon.svg     ícone
server.js      servidor local para testes
docs/          imagens deste README
CONTEXT.md     contexto técnico para continuar o projeto
```

Para entender o código ou continuar com outra IA, comece pelo [CONTEXT.md](CONTEXT.md).

## Limites

- Os números DMC são aproximados, porque a tabela de cores não é oficial. Confira com a linha na mão antes de comprar.
- O gráfico inteiro vai até 300 × 300 pontos.
- A quantidade de meadas é uma estimativa, com 2 fios e 25% de sobra.
- O trabalho fica salvo só no navegador em que foi feito.

## Créditos

- Cores DMC: [sharlagelfand/dmc](https://github.com/sharlagelfand/dmc) (MIT), com dados de [adrianj/CrossStitchCreator](https://github.com/adrianj/CrossStitchCreator), que não informa licença. Veja [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- Letras: [Google Fonts](https://fonts.google.com).
- DMC é marca do seu titular. Este projeto não tem ligação com a empresa.

## Licença

O código está sob a licença [MIT](LICENSE): pode usar, modificar e distribuir, mantendo o aviso de autoria. Os itens de terceiros seguem os termos indicados em Créditos.
