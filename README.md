# Exemplo de uso do DAC com DMA (Mini gerador de sinais)

Este exemplo demonstra como utilizar o DAC (Digital to Analog Converter) do microcontrolador STM32 em conjunto com o DMA (Direct Memory Access) para gerar sinais analógicos de forma eficiente.

No exemplo são implementadas funções para gerar formas de onda senoidal, quadrada, dente de serra e triangular, que possuem frequência ajustável pelo potenciômetro conectado ao ADC (Analog to Digital Converter).

Ao pressionar o botão azul, o sistema alterna entre as diferentes formas de onda, permitindo ao usuário observar as mudanças no sinal de saída.

Observe a forma de onda gerada no osciloscópio através do pino de saída do DAC (neste caso, o pino PA4).
