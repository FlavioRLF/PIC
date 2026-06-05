# Projeto Motor

## Objetivo

Demonstrar o acionamento sequencial de saidas digitais, simulando etapas de controle para cargas, LEDs ou motor.

## Microcontrolador

- PIC16F877A

## Perifericos simulados

- Saidas digitais no `PORTB`.
- Cargas ou indicadores conectados aos pinos de saida.

## Funcionamento

O programa configura o `PORTB` como saida e executa uma sequencia continua de acionamentos:

1. Liga `RB3` por 1 segundo e desliga.
2. Liga `RB4` e `RB5` por 1 segundo e desliga.
3. Liga `RB6` e `RB7` por 1 segundo e desliga.

A sequencia se repete indefinidamente.

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `RB3` | Saida da primeira etapa |
| `RB4` | Saida da segunda etapa |
| `RB5` | Saida da segunda etapa |
| `RB6` | Saida da terceira etapa |
| `RB7` | Saida da terceira etapa |

## Arquivos principais

- `ProjectMotor.pdsprj`: projeto da simulacao no Proteus.
- `CodigoMotor/ProjectMotor.c`: codigo-fonte principal.
- `CodigoMotor/ProjectMotor.hex`: firmware compilado carregado no PIC.

## Como executar a simulacao

1. Abra `Projeto Motor/ProjectMotor.pdsprj` no Proteus.
2. Confirme que o PIC16F877A esta usando `Projeto Motor/CodigoMotor/ProjectMotor.hex`.
3. Inicie a simulacao.
4. Observe a ativacao sequencial das saidas ligadas ao `PORTB`.

## Pontos de estudo

- Configuracao de portas digitais com `TRISB`.
- Escrita individual em bits como `RB3_bit`, `RB4_bit` e similares.
- Temporizacao simples com `delay_ms`.
- Sequenciamento de atuadores.

## Observacoes

Apesar do nome do projeto indicar motor, o codigo demonstra principalmente uma sequencia de saidas digitais. A interpretacao exata depende dos componentes conectados no circuito do Proteus.
