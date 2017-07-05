Todos os métodos descritos na documentação são equivalentes ao métodos publicados na API original do telegram. (veja: [Telegram métodos](https://core.telegram.org/bots/api#available-methods)). As nomenclaturas dos métodos, funções e variáveis são _case sensitive_. Ou seja, havendo diferenciação entre caracteres maiúsculos e minúsculos.

Antes de começar é preciso criar um bot por meio do [@BotFather](https://telegram.me/botfather) seguindo os simples passos. (veja: [Criar bot](https://core.telegram.org/bots#6-botfather)). Após a criação é retorna um id único e exclusivo denominado de _token_ com o qual irá fornecer acesso aos métodos e atualizações do mesmo.

#### Importando API

Para a utilização dos recursos é necessário importar a API em seu script por meio do comando _source_ ou _._

```
$ source ShellBot.sh
```

> Nota: Caso o arquivo esteja em um diretório diferente do seu projeto, será preciso informar o caminho completo do arquivo. Nâo é necessário aplicar permissão de execução a API.

#### Inicializando bot

Após importar a API é necessário a inicialização do bot por meio do método [ShellBot.init](https://github.com/shellscriptx/ShellBot/wiki/M%C3%A9todos#shellbotinit). A inicialização faz com que todos os demais métodos sejam declarados e atrelados ao TOKEN informado, caso contrário uma mensagem de erro será apresentada.

```
$ ShellBot.init --token <seu_token>
```

Certifique-se que o bot foi inicializado corretamente consultando suas informações utilizando o método [ShellBot.getMe](https://github.com/shellscriptx/ShellBot/wiki/M%C3%A9todos#shellbotgetme). Este método retorna as informações básicas referentes ao bot. São elas: id, username, first_name e last_name.

```
id|username|first_name|last_name
```
> Nota: Os valores são seprados pelo delimitador '|' PIPE.

#### Delimitador '|'

O ShellBot utiliza o caractere '|' PIPE como delimitador padrão, separando os valores retornados pelos métodos. A ordem dos campos é estática e pré-definida pelo método chamador.

#### Valor: Null

É retornado sempre que o valor de um campo for vazio ou nulo.

Exemplo:
```
ShellBot.getMe
```

retorno

12345678|meubot|meubot|null

#### Métodos

Todas os métodos disponíveis no ShellBot.sh mantem a mesma nomenclatura dos métodos da API telegram, precedendo apenas o nome da API antes de cada nome.

Exemplo:
```
ShellBot.metodo
```

Cada método possui seus parâmetros, valores e tipos que devem ser passados juntamente com a função; Mantendo a metodologia de comandos Unix/Linux.

Exemplo:

```
ShellBot.metodo --param1 arg --param2 arg ...
```

> Nota: O argumento é obrigatório quando o parâmetro é informado ou quando há parâmetros obrigatórios.

Os métodos suportam parâmetros longos e curtos. Parâmetros longos são precedidos de -- antes do nome, enquanto os curtos são precedidos de - seguido de um caractere único.

Exemplos:

```
ShellBot.metodo --param1 arg1 --param2 arg2 ...
```

ou

```
ShellBot.metodo -p arg1 -p arg2 ...
```

É possível mesclar ambos parâmetros no mesmo método.

Exemplo:

```
ShellBot.metodo -p1 arg1 --param2 arg2
```

#### Retorno

Os métodos retornam um valor de status após a sua execução, que pode ser acessado através da variável $?. Esses valores indicam se um processo teve êxito.

Valores:

Status | Descrição|
-------|---------|
0 	|Sucesso
1 	|Erro

#### Erros

O tratamento de erros é aplicado em dois níveis. Sendo o primeiro pela API interna do ShellBot onde são mapeados erros de sintaxe, parâmetros ou argumentos inválidos. No segundo são tratados os erros gerados pelos servidores do Telegram.

TAG   | Ação |
------|------|
API   |Trata-se o erro interno, retornando o status 1 e o script ou thread é finalizado.
TG    |Trata-se o erro externo, retornando o status 1, porém o script não é finalizado.