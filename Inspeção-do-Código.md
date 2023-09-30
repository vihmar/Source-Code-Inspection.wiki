| Classe onde se encontra  | Descrição                                                                                                           | Tipo        | Impacto  |
|--------------------------|---------------------------------------------------------------------------------------------------------------------|-------------|----------|
| TicketMachine            | O "getTroca" não está usando o "TrocoIterator", está usando um Iterator para Integer qualquer                       | Comissão    | Alto     |
| TicketMachine            | Classe TicketMachine está recebendo "valor" ao invés de "precoBilhete"                                              | Comissão    | Baixo    |
| Troco                    | "Está sendo realizado o acesso na possição 1 do array ""papeisMoedas"" 2 vezes. Seria correto para a nota 2 acessar o array 0 ao invés de 1.".                                     | Dados       | Alto     |
| TrocaIterator            | Há um método a mais na classe "TrocaIterator":remove"                                                       | Excesso     | Baixo    |
| TicketMachine            | Dentro da função inserir está sempre acessando a posição "1" dentro da condição, sendo necessário que fosse "i".                                                                | Dados       | Alto     |
| Troco                    |  O 6x Whiles dentro do contrutor são infinitos, pelo fato de que não está sendo atualizado o valor dentro deles.    | Controle    | Alto     |
| Troco                    | O laço de repetição encontrado no "hasNext()" está com "i++", tornando-o infinito       | Dados       | Alto     |
| Troco                    |  O laço de repetição encontrado no "next()" está com "i++", tornando-o infinito                                   | Dados       | Alto     |
| Troco                    | Não há necessidade de uso de while no construtor, tendo em vista que é possível calcular de maneira mais eficiente                                      | Desempenho  | Baixo    |
| TicketMachine            | O getTroco está retornando null, ou seja, não está devolvendo o troco ao cliente  | Comissão    | Alto     |
| SaldoInsuficienteExeception                    | O Exeception está vazio.                                      | Omissão | Baixo    |
| PapelMoedaExeception | O Exeception está vazio.  | Omissão    | Baixo     |
