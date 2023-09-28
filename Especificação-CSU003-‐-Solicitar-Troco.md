| Identificador      | CSU01                                                                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Nome               | Solicitar Troco                                                                                                                           |
| Autores            | Cliente                                                                                                                                     |
| Sumário            | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| Complexidade       | Fácil                                                                                                                                       |
| Regras de Negócio  | N/D                                                                                                                                         |
| Pré-Condições      | N/D                                                                                                                                         |
| Pós-Condições      | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.                                                                                     |
| Ponto de Inclusão  | N/D                                                                                                                                         |
| Pontos de Extensão | N/D                                                                                                                                         |

***

### Fluxo Principal:

| Ações do Ator                               | Ações do Sistema                                                                      |
|---------------------------------------------|---------------------------------------------------------------------------------------|
| 1. O Cliente solicita devolução do saldo restante como troco. |                                                                     |
|                                             | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |
|                                             | 3. O Sistema zera o valor do saldo.                                   |
|                                             | 4. O Sistema informa o saldo atual. Caso de Uso é encerrado.                          |
