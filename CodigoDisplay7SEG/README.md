# CodigoDisplay7SEG

## Objetivo

Demonstrar o controle de um display de 7 segmentos usando as saidas digitais do microcontrolador.

## Microcontrolador

- PIC16F628A

## Perifericos simulados

- Display de 7 segmentos.
- Saidas digitais no `PORTB`.

## Funcionamento

O programa configura todos os pinos do `PORTB` como saida e escreve codigos hexadecimais correspondentes aos digitos do display de 7 segmentos.

A sequencia exibida e regressiva, de 9 ate 0, com intervalo de 1 segundo entre cada digito.

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `PORTB` | Segmentos do display |
| `RB0` a `RB6` | Linhas de controle dos segmentos |

## Arquivos principais

- `../Display7SEG.pdsprj`: projeto da simulacao no Proteus.
- `CodigoDisplay7SEG.c`: codigo-fonte principal.
- `CodigoDisplay7SEG.hex`: firmware compilado carregado no PIC.

## Como executar a simulacao

1. Abra `Display7SEG.pdsprj` no Proteus.
2. Confirme que o PIC16F628A esta usando `CodigoDisplay7SEG/CodigoDisplay7SEG.hex`.
3. Inicie a simulacao.
4. Observe o display contando de 9 ate 0 continuamente.

## Pontos de estudo

- Configuracao de direcao com `TRISB`.
- Escrita direta em `PORTB`.
- Representacao dos digitos por mascara hexadecimal.
- Uso de atraso com `Delay_ms`.

## Observacoes

O vetor `vetor[]` contem os padroes de acionamento dos segmentos. Se o display usado na simulacao for de tipo diferente, como anodo comum em vez de catodo comum, os valores podem precisar ser invertidos.
