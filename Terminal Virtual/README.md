# Terminal Virtual

## Objetivo

Demonstrar comunicacao serial UART entre o PIC e o terminal virtual do Proteus para controle de LEDs por comandos de texto.

## Microcontrolador

- PIC16F877A

## Perifericos simulados

- UART.
- Terminal virtual.
- LEDs conectados a saidas digitais.

## Funcionamento

O programa inicializa a UART em 9600 bps e envia instrucoes para o terminal virtual. Quando um caractere e recebido, ele e ecoado de volta no terminal e usado como comando:

| Comando | Acao |
| --- | --- |
| `r` | Liga o LED vermelho por 1 segundo |
| `y` | Liga o LED amarelo por 1 segundo |
| `g` | Liga o LED verde por 1 segundo |

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `RB0` | LED vermelho |
| `RB2` | LED amarelo |
| `RB3` | LED verde |
| UART do PIC | Comunicacao com terminal virtual |

## Arquivos principais

- `TerminalProject.pdsprj`: projeto da simulacao no Proteus.
- `CodigoTerminal/TerminalProject.c`: codigo-fonte principal.
- `CodigoTerminal/TerminalProject.hex`: firmware compilado carregado no PIC.

## Como executar a simulacao

1. Abra `Terminal Virtual/TerminalProject.pdsprj` no Proteus.
2. Confirme que o PIC16F877A esta usando `Terminal Virtual/CodigoTerminal/TerminalProject.hex`.
3. Inicie a simulacao.
4. No terminal virtual, envie `r`, `y` ou `g`.
5. Observe o LED correspondente acender por 1 segundo.

## Pontos de estudo

- Inicializacao da UART com `UART1_Init`.
- Envio de texto com `UART1_Write_Text`.
- Verificacao de dados recebidos com `UART1_Data_Ready`.
- Leitura de caracteres com `UART1_Read`.
- Controle de saidas digitais a partir de comandos seriais.

## Observacoes

O codigo usa comandos simples de um caractere. Novos comandos podem ser adicionados expandindo as comparacoes feitas apos a leitura da UART.
