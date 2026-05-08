# Cruzeiro club animation

Este projeto explora o poder das animações em CSS puro. Através de **Keyframes**, o escudo do Cruzeiro percorre a tela utilizando as propriedades  **scale, rotate e translate**. Além disso, o projeto conta com uma alternância dinâmica dos nomes dos jogadores, realizada via manipulação de **conteúdo no CSS**.


### 🚀 Demonstração

Visualize o projeto em funcionamento através do link abaixo:

<a href="https://dcastrodev.github.io/cruzeiro-club/">🔗 Live Demo</a>


## Tecnologias utilizadas

- HTML5
- CSS3

## 🛠️ Propriedades e Conceitos Aplicados
-  **CSS Transform:** Manipulação espacial do escudo utilizando `scale(), rotate() e translate()`.

- **Keyframes Estratégicos:** Controle preciso do timing para coordenar o movimento da logo com a exibição de textos.

- **Manipulação de content:**  Uso do pseudo-elemento `::after` para alternar o nome de 3 jogadores do elenco, alterando a propriedade `content` diretamente nos keyframes.

- **Layout & Posicionamento:** Combinação de `position: absolute` com `transform` para garantir que os elementos se movimentem de forma síncrona em relação ao container pai (wrapper).


## Layout Preview
<br>
<div align="center">
<img src="./src/images/cruzeiro-club.gif"  width="600"/>
</div>

