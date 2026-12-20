# 03 - Consultas, monitoramento e flags no Linux

Esta categoria é uma das principais para quem quer aprender mais sobre os
comandos e suas variações, observar os processos que estão rodando na
máquina e avançar no Linux.

## O que são flags?

Flags são complementos dos comandos que modificam a maneira como eles se
comportam. Cada comando possui as suas próprias flags, por exemplo,
`ls -a` lista todos os arquivos, incluindo os ocultos. Por isso é
importante saber consultar os comandos para conhecer suas variações, o que
será feito com `man` e `--help`.

## man

Exibe a documentação de comandos e programas em texto puro. Com ele você
vê a sintaxe, as flags, a descrição e a função do comando.

**Exemplo:**

    usuario@usuario:~$ man ls

**Resultado:**

```
NAME
       ls - List directory contents

SYNOPSIS
       ls [OPTION]... [FILE]...

DESCRIPTION
       List directory contents.

OPTIONS
       -a, --all
              Do not ignore entries starting with .

       -l     Use a long listing format.
       ...
```

Dentro do `man`: use as *setas* ou *Espaço* para rolar, `/palavra`
para buscar e `q` para sair.

**Atenção**

Algumas documentações estão traduzidas para o português, mas
geralmente você vai encontrá-las em inglês.

## --help

Apesar de ser uma flag, ela funciona na maioria dos comandos e exibe as
flags e a sintaxe de forma mais direta e resumida que o `man`.

**Exemplo:**

    usuario@usuario:~$ ls --help

**Resultado:**

```
Uso: ls [OPÇÃO]... [ARQUIVO]...

Options:
  -a, --all      Exibe todos os arquivos, incluindo os ocultos.
  -l, --long     Exibe informações detalhadas.
  -1             Exibe um arquivo por linha.
  ...
```

## top

Exibe em tempo real os processos da máquina, sejam programas ou serviços
do próprio sistema.

**Exemplo:**

    usuario@usuario:~$ top

Ele mostra o identificador (PID) e o usuário de cada processo, além do
uso de CPU e de memória. Para sair, aperte `q`.

**Atenção**

Existem alternativas ao `top` com visual mais fácil de ler, como o
`bashtop`. Para instalar, use o `apt`, `sudo apt install bashtop`.

## ncdu

Ajuda a visualizar o uso do armazenamento, mostrando quanto espaço cada
pasta e arquivo ocupa. Não é obrigatório, mas é muito útil para descobrir
o que está ocupando espaço. Ele não vem instalado por padrão:
`sudo apt install ncdu`.

**Exemplo:**

    usuario@usuario:~$ ncdu

Navegue com as setas, entre nas pastas com `Enter` e saia com `q`.