![ShellBot](https://github.com/shellscriptx/ShellBot/blob/master/ShellBot.png)

Acredito que você já tenha ouvido falar no Telegram ou até mesmo utiliza o aplicativo como padrão para troca de mensagens. Ele possui inúmeros recursos, porém existe um que merece ser mencionado; O suporte a bots, tão comumente chamados de robôs e é claro, o Telegram disponibiliza sua API para desenvolvedores criarem seus próprios bots para as mais diversas finalidades.

https://core.telegram.org/

Você também irá encontrar APIs não oficiais desenvolvidas em diversas linguagens, tais como: Java, Python, PHP, C#, Lua, Go e etc.

https://core.telegram.org/bots/samples

## ShellBot

Infelizmente não havia encontrado nenhum projeto desenvolvido em shell script para este propósito. No início, minha ideia era apenas criar um simples bot de boas-vindas em shell puro e felizmente tive êxito (https://t.me/shellscriptx_bot). Com o tempo novos recursos foram surgindo e a manutenção do código ficou cada vez mais difícil devido a ausência de uma API, foi então que a necessidade de criar uma surgiu e então nasceu o ShellBot. 

**ShellBot** é API desenvolvida em [shell script](https://pt.wikipedia.org/wiki/Shell_script) que auxilia a criação de bot's na plataforma [Telegram](https://core.telegram.org). Sua biblioteca é constituída de um conjunto de métodos que mantém a nomenclatura padrão. O fato de ter sido desenvolvido na linguagem nativa do sistema Linux, mantém a compatibilidade nas distribuições que possuem o interpretador de comandos [bash](https://pt.wikipedia.org/wiki/Bash) e com o mínimo de dependências; Faz do ShellBot uma boa alternativa na criação de bot's para auditoria de serviços.

## Introdução

Para entender os conceitos e funcionamento do **shellbot** leia atentamente as instruções disponbilizadas junto ao projeto. 

Veja os tópicos a seguir:

1. [Importando API](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#importando-api)
2. [Inicializando bot](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#inicializando-bot)
3. [Variáveis](https://github.com/shellscriptx/ShellBot/wiki/Vari%C3%A1veis)
4. [Retorno dos métodos](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#retorno)
5. [Threads](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#threads)
6. [Aplicação](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#aplica%C3%A7%C3%A3o)
7. [Criando um Bot Unit Service](https://github.com/shellscriptx/ShellBot/wiki/Introdu%C3%A7%C3%A3o-a-API#bot-unit-service-systemd)
8. [Funções](https://github.com/shellscriptx/shellbot/wiki/Fun%C3%A7%C3%B5es)
9. [Métodos](https://github.com/shellscriptx/shellbot/wiki/M%C3%A9todos)
