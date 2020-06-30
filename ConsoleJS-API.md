# ConsoleJS API

## Console API

Essa ferramenta é usada pra interagir com o console app.

### Métodos

`console.log(...params)`

Utilizado para a emissão de informações de registro em geral. A cor do texto é verde.

`console.error(...params)`

Emite uma mensagem de erro. A cor do texto é vermelho.

`console.warn(...params)`

Emite uma mensagem de aviso. A cor do texto é amarelo.

`console.info(...params)`

Emite uma mensagem de informação. A cor do texto é branco.

`console.time(timername)`

Inicia um contador de tempo com o nome especificado no parâmetro `timername`.

`console.timeEnd(timrename)`

Finaliza um contador de tempo com o nome especificado no parâmetro `timername` e emite o tempo e registros do contador de tempo em milisegundos desde o seu início. A cor do texto é branco.

`console.count(label)`

Mostra o valor de quantas vezes foi chamada a label. A cor do texto é branco.

`toString()`

Retorna uma string `[object Console]`