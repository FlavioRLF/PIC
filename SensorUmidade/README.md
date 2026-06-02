# SensorUmidade

## Objetivo

Simular a leitura de um sensor de umidade do solo usando entrada analogica e exibir o valor convertido em porcentagem no LCD.

## Microcontrolador

- PIC16F877A

## Perifericos simulados

- Sensor analogico ligado ao canal `AN0`.
- Conversor ADC interno do PIC.
- LCD 16x2.

## Funcionamento

O programa configura `RA0` como entrada analogica, inicializa o ADC e le continuamente o canal 0. O valor lido varia de 0 a 1023 e e convertido para uma escala percentual de 0 a 100%.

O LCD exibe o titulo da simulacao na primeira linha e o valor de umidade na segunda linha.

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `RA0/AN0` | Entrada analogica do sensor |
| `RB2` | `LCD_RS` |
| `RB3` | `LCD_EN` |
| `RB4` | `LCD_D4` |
| `RB5` | `LCD_D5` |
| `RB6` | `LCD_D6` |
| `RB7` | `LCD_D7` |

## Arquivos principais

- `solo.pdsprj`: projeto da simulacao no Proteus.
- `CodigoSolo/CodigoSolo.c`: codigo-fonte principal.
- `CodigoSolo/CodigoSolo.hex`: firmware compilado carregado no PIC.
- `SensorUmidade.mp4`: video demonstrativo presente no diretorio do projeto.

## Como executar a simulacao

1. Abra `SensorUmidade/solo.pdsprj` no Proteus.
2. Confirme que o PIC16F877A esta usando `SensorUmidade/CodigoSolo/CodigoSolo.hex`.
3. Inicie a simulacao.
4. Varie o sinal analogico do sensor e observe a porcentagem de umidade no LCD.

## Pontos de estudo

- Configuracao de entrada analogica.
- Inicializacao e leitura do ADC com `ADC_Init` e `ADC_Read`.
- Conversao de escala de `0-1023` para porcentagem.
- Conversao de numero para texto com `FloatToStr_FixLen`.
- Exibicao de valores dinamicos no LCD.

## Observacoes

A conversao usada no codigo considera uma relacao linear entre a leitura ADC e a porcentagem de umidade. Em sensores reais, pode ser necessario calibrar os limites minimo e maximo.
