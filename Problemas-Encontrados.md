### Problemas Encontrados

Segue abaixo uma lista dos problemas encontrados no desenvolvimento do protótipo de impressão das informações das salas
num monitor utilizando uma placa Arduino UNO:

1- Não possuimos as resistências com valores apropriados para a montagem do circuito externo de envio dos dados para abaixo
porta VGA;
2- Não possuimos um adaptados macho/fêmea da porta VGA, com isto ficou muito complicado montar o circuito tendo de encaixar
todos os fios diretamente no monitor;
3- São muitas conexões de fios entre o monitor, a protoboard e a placa do Arduino, sendo que se um único fio estiver mal 
conectado, nada será impresso no monitor. Isto dificultou bastante a montagem do circuito;
4- Para monitores não CRT, é necessário um tratamento nas tensões enviadas para o monitor com o uso de transistores porta
exemplo, e também não possuimos estes componentes.