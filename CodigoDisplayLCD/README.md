# CodigoDisplayLCD

## Objetivo

Demonstrar a leitura de um teclado matricial e a exibicao das teclas pressionadas em um LCD 16x2.

## Microcontrolador

- PIC16F877A

## Perifericos simulados

- LCD 16x2.
- Teclado matricial.
- Portas digitais `PORTB` e `PORTD`.

## Funcionamento

O programa inicializa o LCD e o teclado. A primeira linha do LCD mostra a mensagem `Digite:` e a segunda linha recebe os caracteres digitados.

Cada tecla pressionada no keypad e convertida para o caractere ASCII correspondente. A tecla `ON/C` limpa o LCD e reinicia a posicao de escrita.

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `RB2` | `LCD_RS` |
| `RB3` | `LCD_EN` |
| `RB4` | `LCD_D4` |
| `RB5` | `LCD_D5` |
| `RB6` | `LCD_D6` |
| `RB7` | `LCD_D7` |
| `PORTD` | Teclado matricial |

## Arquivos principais

- `../ProjectLCD.pdsprj`: projeto da simulacao no Proteus.
- `ProjectDisplayLCD.c`: codigo-fonte principal.
- `ProjectDisplayLCD.hex`: firmware compilado carregado no PIC.

## Como executar a simulacao

1. Abra `ProjectLCD.pdsprj` no Proteus.
2. Confirme que o PIC16F877A esta usando `CodigoDisplayLCD/ProjectDisplayLCD.hex`.
3. Inicie a simulacao.
4. Pressione teclas no keypad e observe os caracteres aparecendo no LCD.

## Pontos de estudo

- Uso das rotinas `Lcd_Init`, `Lcd_Out`, `Lcd_Chr` e `Lcd_Cmd`.
- Uso das rotinas `Keypad_Init` e `Keypad_Key_Click`.
- Conversao de codigos do teclado para caracteres ASCII.
- Controle de posicao no LCD.

## Observacoes

O codigo limita a escrita a 16 caracteres na segunda linha. A tecla de limpeza reinicia o texto e volta a exibicao inicial.
