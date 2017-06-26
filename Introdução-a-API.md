Todos os métodos descritos na documentação são equivalentes ao métodos publicados na API original do telegram. (veja: [Telegram métodos](https://core.telegram.org/bots/api#available-methods)). As nomenclaturas dos métodos, funções e variáveis são _case sensitive_. Ou seja, havendo diferenciação entre caracteres maiúsculos e minúsculos.

Antes de começar é preciso criar um bot por meio do [@BotFather](https://telegram.me/botfather) seguindo os simples passos. (veja: [Criar bot](https://core.telegram.org/bots#6-botfather)). Após a criação é retorna um id único e exclusivo denominado de _token_ com o qual irá fornecer acesso aos métodos e atualizações do mesmo.

#### Importando API

Para a utilização dos recursos é necessário importar a API em seu script por meio do comando _source_ ou _._

```
$ source ShellBot.sh
```

> Nota: Caso o arquivo esteja em um diretório diferente do seu projeto, será preciso informar o caminho completo do arquivo. Nâo é necessário aplicar permissão de execução a API.

#### Inicializando bot

Após importar a API é necessário a inicialização do bot, que é realizada por meio do método [ShellBot.init](https://github.com/shellscriptx/ShellBot/wiki/M%C3%A9todos#shellbotinit), caso contrário uma mensagem de erro será apresentada.

```
$ ShellBot.init --token <seu_token>
```

Certifique-se que o bot foi criado corretamente consultando suas informações, utilizando [ShellBot.getMe](https://github.com/shellscriptx/ShellBot/wiki/M%C3%A9todos#shellbotgetme). 

Se tudo estiver correto será retornado as seguintes informações se
