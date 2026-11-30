# Projetos PIC no Proteus

[English](README.md) · **Português (Brasil)**

Este repositorio reune simulacoes didaticas com microcontroladores PIC, desenvolvidas em C para uso em ambiente como mikroC for PIC e simuladas no Proteus/ISIS.

Os projetos sao independentes entre si e demonstram recursos basicos de sistemas embarcados, como controle de GPIO, display de 7 segmentos, LCD, teclado matricial, leitura analogica, comunicacao UART e interrupcao externa.

## Ferramentas utilizadas

- Proteus/ISIS para abrir e executar as simulacoes.
- mikroC for PIC ou ambiente compativel para editar e recompilar os codigos em C.
- Microcontroladores PIC16F628A e PIC16F877A.

## Projetos

| Projeto | Microcontrolador | Tema | Perifericos principais |
| --- | --- | --- | --- |
| [CodigoDisplay7SEG](CodigoDisplay7SEG/README.md) | PIC16F628A | Display de 7 segmentos | Display 7 segmentos, GPIO |
| [CodigoDisplayLCD](CodigoDisplayLCD/README.md) | PIC16F877A | LCD com teclado matricial | LCD 16x2, keypad |
| [SensorUmidade](SensorUmidade/README.md) | PIC16F877A | Sensor analogico de umidade | ADC, LCD 16x2, sensor em AN0 |
| [Projeto Motor](Projeto%20Motor/README.md) | PIC16F877A | Acionamento sequencial de saidas | GPIO, cargas simuladas |
| [Terminal Virtual](Terminal%20Virtual/README.md) | PIC16F877A | Controle por UART | UART, terminal virtual, LEDs |
| [Projeto Interrupt](Projeto%20Interrupt/README.md) | PIC16F628A | Interrupcao externa | Entrada RB0, saidas RB4/RB5 |

## Como executar uma simulacao

1. Abra o arquivo `.pdsprj` correspondente no Proteus.
2. Verifique se o microcontrolador esta apontando para o arquivo `.hex` do mesmo projeto.
3. Execute a simulacao no Proteus.
4. Para alterar o comportamento, edite o arquivo `.c`, recompile no mikroC for PIC e carregue o novo `.hex` no componente PIC.

## Arquivos comuns

- `.pdsprj`: projeto de simulacao do Proteus.
- `.c`: codigo-fonte principal.
- `.hex`: firmware compilado usado pelo microcontrolador na simulacao.
- `.asm`, `.lst`, `.log`, `.dbg`, `.dct`, `.cfg`, `.mcppi`: arquivos gerados ou auxiliares do ambiente de compilacao/debug.

## Observacoes

Este repositorio tem foco educacional. Os codigos sao diretos e priorizam demonstrar o funcionamento dos perifericos. Para evoluir a organizacao do projeto, seria interessante adicionar um `.gitignore`, separar artefatos gerados dos fontes principais e padronizar a codificacao dos comentarios.
