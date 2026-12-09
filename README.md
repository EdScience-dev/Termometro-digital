# Termometro-digital

Termômetro digital com termistor NTC: lê a temperatura e envia os valores pela porta serial em tempo real, para plotagem (ex.: Serial Plotter do Arduino IDE) e compartilhamento dos dados.

Autor: Edelvan Chagas

## Como funciona

O sketch (`Termistor data streamer.ino`) lê um termistor NTC ligado em divisor de tensão no pino analógico `A0` e calcula a temperatura pelo modelo Beta:

- Faz a média de algumas leituras do ADC para reduzir ruído.
- Converte a leitura em tensão e, pelo divisor, na resistência do termistor `Rt`.
- Aplica `T = Beta / ln(Rt / Rx)` e imprime a temperatura em °C na serial.

Saída: uma leitura de temperatura por linha, a cada ~100 ms, a **9600 bps**. Abra o **Serial Plotter** (ou o Monitor Serial) do Arduino IDE para ver o gráfico em tempo real.

## Circuito

| Item | Valor no sketch |
|---|---|
| Termistor NTC — Beta | 3600 K |
| Resistência nominal `R0` a 25 °C | 10 kΩ |
| Resistor do divisor `R` | 20 kΩ |
| Alimentação `Vcc` | 5 V |
| Pino de leitura | A0 |
| Amostras por leitura | 5 |

Divisor de tensão: `Vcc → R (20 kΩ) → nó A0 → termistor → GND`.

Ajuste `beta`, `r0`, `R` e `vcc` no início do sketch conforme o seu termistor e a tensão da sua placa (use `vcc = 3.3` e o ADC correspondente em placas de 3,3 V).

## Exemplo de saída

Saída no **Serial Plotter** do Arduino IDE: uma linha de temperatura por amostra, a cada ~100 ms.

![Serial Plotter — exemplo ilustrativo](screenshots/serial-plotter-exemplo.png)

> Imagem **ilustrativa**: gerada rodando a própria fórmula do sketch sobre um perfil de temperatura simulado (25 °C → ~34 °C ao tocar o termistor → esfria). **Não é uma medição real** — para o gráfico de verdade, abra o Serial Plotter com o Arduino conectado.

## Como usar

1. Abra `Termistor data streamer.ino` no Arduino IDE.
2. Selecione a placa e a porta, e carregue.
3. Abra o Serial Plotter (ou o Monitor Serial) em 9600 bps.

## Aviso

O modelo Beta é uma aproximação. Para medição precisa, calibre os parâmetros do termistor e confira a tensão de referência do ADC da sua placa.
