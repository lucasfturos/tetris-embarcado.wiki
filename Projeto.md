## Bibliotecas

Para compilar o programa na sua Arduino IDE é necessário incluir as seguintes bibliotecas, sendo elas:

 - [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306);
 - [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library);

## Interface gráfica

Na pasta img ficará todas as imagens e o backup do arquivo do GIMP.

Site utilizado para converter as imagens para BMP (bitmap) para a UI do projeto:

 - [image2cpp](https://javl.github.io/image2cpp)

Imagens utilizadas para a UI:

 - [User: DEZALB / Site: Pixabay](https://pixabay.com/pt/photos/r%c3%bassia-moscou-lugar-vermelho-igreja-1199330)

Editor de imagens:

 - [GIMP](https://www.gimp.org)

## Hardware

<p>O diagrama esta sendo feito no software <a href="https://www.simulide.com/p/home.html" target="_blank">SimulIDE</a>, ele foi utilizado como base para montar o circuito no simulador online e também para testes off-line (será feita alterações no diagrama caso for necessário):</p>

<p><img width="80%" src="https://github.com/lucasfturos/tetris-embarcado/blob/5a6b4f346672b16531ce58524b32e4492f6a1209/img/diagrama_do_circuito.png" alt="diagrama_do_circuito" /></p>

<p>Fonte: o autor (2023).</p>

<p>As letras presente nos botões do diagrama são mapas para agilizar os testes, ao invés de clicar com o mouse no botão, pode-se usar o teclas do teclado para efetuar o click</p>
<p>Site onde estou fazendo as simulações do circuito:</p>

 - [Projeto tetris-embarcado / Wokwi](https://wokwi.com/projects/362994773054940161)

### Circuito

Na figura logo abaixo temos o circuito montado na protoboard e as telas:

<p><img width="80%" src="https://github.com/lucasfturos/tetris-embarcado/blob/02d17e0e28e17ef13eeea34084850c92e6415d2b/img/circuito.jpg" alt="Circuito do projeto" /></p>
<p>Fonte: o autor (2023).</p>

### Telas do jogo

**Tela inicial**

<p><img width="80%" src="https://github.com/lucasfturos/tetris-embarcado/blob/02d17e0e28e17ef13eeea34084850c92e6415d2b/img/tela-logo.jpg" alt="Tela inicial" /></p>
<p>Fonte: o autor (2023).</p>

**Tela do jogo em andamento**

<p><img width="80%" src="https://github.com/lucasfturos/tetris-embarcado/blob/02d17e0e28e17ef13eeea34084850c92e6415d2b/img/tela-jogo.jpg" alt="Tela do jogo" /></p>
<p>Fonte: o autor (2023).</p>

**Tela de GameOver**

<p><img width="80%" src="https://github.com/lucasfturos/tetris-embarcado/blob/02d17e0e28e17ef13eeea34084850c92e6415d2b/img/tela-gameover.jpg" alt="Tela do jogo" style="object-fit: cover; object-position: -20% 0;" /></p>
<p>Fonte: o autor (2023).</p>