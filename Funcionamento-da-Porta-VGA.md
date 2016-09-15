### Funcionamento da Porta VGA

Em resumo, a saída VGA é analógica, ou seja, as informações enviadas para a porta VGA são valores de tensão que vão de 0V a 0,7V. Sua entrada possui 15 pinos, sendo que para este projetos serão necessãrias apenas 5 pinos. São eles:

- Pino 1 RED: Define a tonalidade de vermelho do pixel a ser impresso;
- Pino 2 GREEN: Define a tonalidade de verde do pixel a ser impresso;
- Pino 3 BLUE: Define a tonalidade de azul do pixel a ser impresso;
- Pino 13 HSYNC: Sinal de controle para a impressão horizontal;
- Pino 14 VSYNC: Sinal de controle para a impressão vertical.

Os demais pinos são todos aterrado (GND).

![](https://www.google.com.br/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwiW08vQ75HPAhVCgpAKHbYdAdsQjRwIBw&url=http%3A%2F%2Fwww.embarcados.com.br%2Fcontrolador-vga-parte-1%2F&psig=AFQjCNF2puPNZSx7jpkm3nn_rq0U6A6PSg&ust=1474046043627313)

A impressão dos pixels é feita seguindo a ordem da esquerda para a direita e de cima para baixo.

Existe também uma região ativa de impressão no monitor, onde é definida a área onde será impressa a imagem em si. Na geração de uma imagem de 640X480, a qual será a região ativa, existem alguns intervalos de pixels antes do início da impressão na esquerda e ao fim da impressão na direita. Este intervalo será de 48 pulsos de clock no primeiro caso (front porch) e de 16 pulsos de clock no segundo (back porch). Sendo que a cada pulso de clock um pixel é impresso. Estes intervalos servem para dar tempo ao processamento dos dados a serem impressos na região ativa.

[[File:porta-vga.gif|caption]]

Caso a sincronia dos sinais de controle e de eração de cores não esteja rigorosamente compatível, a imagem será
rejeitada pelo monitor e será, provavelmente, demonstrada uma imagem "chuviscada".