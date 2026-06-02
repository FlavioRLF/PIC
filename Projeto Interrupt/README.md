# Projeto Interrupt

## Objetivo

Demonstrar o uso de interrupcao externa em um PIC, separando uma tarefa continua no loop principal de uma resposta imediata a evento externo.

## Microcontrolador

- PIC16F628A

## Perifericos simulados

- Entrada digital de interrupcao externa em `RB0`.
- Saidas digitais em `RB4` e `RB5`.

## Funcionamento

O loop principal pisca a saida `RB4` a cada 2 segundos. Em paralelo, a interrupcao externa em `RB0` alterna uma variavel de controle e muda o estado de `RB5`.

Assim, `RB4` continua sendo controlado pelo programa principal, enquanto `RB5` responde ao evento de interrupcao.

## Mapeamento de pinos

| Pino/porta | Funcao |
| --- | --- |
| `RB0` | Entrada de interrupcao externa |
| `RB4` | Saida piscante do loop principal |
| `RB5` | Saida alternada pela interrupcao |

## Arquivos principais

- `ProjectInterrupt.pdsprj`: projeto da simulacao no Proteus.
- `Codigo Interrupt/ProjectInterrupt.c`: codigo-fonte principal.
- `Codigo Interrupt/ProjectInterrupt.hex`: firmware compilado carregado no PIC.

## Como executar a simulacao

1. Abra `Projeto Interrupt/ProjectInterrupt.pdsprj` no Proteus.
2. Confirme que o PIC16F628A esta usando `Projeto Interrupt/Codigo Interrupt/ProjectInterrupt.hex`.
3. Inicie a simulacao.
4. Observe `RB4` piscando continuamente.
5. Acione a entrada ligada a `RB0` e observe `RB5` alternar de estado.

## Pontos de estudo

- Rotina `interrupt`.
- Habilitacao de interrupcoes com `GIE_bit` e `INTE_bit`.
- Configuracao da borda de disparo com `INTEDG_bit`.
- Limpeza da flag de interrupcao `INTF_bit`.
- Uso de variavel de controle para alternar estado.

## Observacoes

O codigo configura a interrupcao externa para borda de descida. O comportamento da simulacao depende do tipo de botao, chave ou sinal conectado ao pino `RB0`.
