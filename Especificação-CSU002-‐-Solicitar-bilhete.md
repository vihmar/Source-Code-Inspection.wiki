| Identificador      | CSU01                                                                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Nome               | Solicitar bilhete                                                                                                                            |
| Autores            | Cliente                                                                                                                                     |
| Sumário            | Um único bilhete de transporte é impresso. |
| Complexidade       | Fácil                                                                                                                                       |
| Regras de Negócio  | N/D                                                                                                                                         |
| Pré-Condições      | N/D                                                                                                                                         |
| Pós-Condições      | Um bilhete é impresso e seu valor é debitado do saldo disponível                                                                                     |
| Ponto de Inclusão  | N/D                                                                                                                                         |
| Pontos de Extensão | N/D                                                                                                                                         |

***

### Fluxo Principal:

| Ações do Ator                               | Ações do Sistema                                                                      |
|---------------------------------------------|---------------------------------------------------------------------------------------|
| 1. O Cliente solicita impressão do bilhete de transporte |                                                                                       |
|                                             | 2. O Sistema verifica o saldo e emite o bilhete. |
|                                             | 3. O Sistema informa o saldo atual. Caso de Uso é encerrado.                                   |


***

### Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete:

| Ações do Ator                               | Ações do Sistema                                                                      |
|---------------------------------------------|---------------------------------------------------------------------------------------|
|  | 1. O Sistema informa que o saldo é insuficiente.                                    |
|                            | 2. Volta ao passo 3 do Fluxo Principal. |