# 04 - Gerenciamento de permissões Linux

Aprender sobre gerenciamento de permissões de arquivos e diretórios é algo fundamental para manter a segurança da sua maquina e para saber sobre segurança, mas antes disso explicarei algumas coisas.

*O que são permissões no Linux?*

As permissões são utilizadas para definir quais permissoes cada entidade terá e qual delas terá sendo essas entidades o `usuario` `grupo` e `outros`

*Que permissões são essas?*

As permissões para cada arquivo serão 3, `ler(r)` `escrever(w)` e `executar(x)`, para conseguirmos ver as permissões de cada, utilizaremos o comando `ls -l`

**Exemplo**

    usuario@usuario: ls -l

Esse comando irá visualizar quais permissões, onde quais usuarios e grupos os arquivos pertencem e o que cada usuário é permitido. Ele funciona com base do rwx, que são as 3 permissões, e os outros espaços são para definir se o usuario, grupo e outros terão permissão para ler, modificar ou executar.

**Resultado**

    drwxrwxr-x  2 usuario grupo 4096 Jun 23 15:12  Musicas
    -rw-rw-r--  1 Usuario grupo    5 Dec 19 14:47  texto.txt


O `d` mostra que é um diretório, e sem o `d` mostra que é um arquivo, onde as permissões estão sendo definidas.

Para poder mudar a permissão precisaremos utilizar um comando próprio para isso, que é:

## chmod

Esse comando permite mudar as permissões de arquivos e diretórios, sejam os usuario grupo e outros, que funciona a base de numeros que define quais permissões cada grupo vai ter, por exemplo `chmod 777` que dá todas as permissões (ler,escrevr e executar) aos 3 grupos, e com `chmod 000` define que nenhuma entidade terá permissão para estes 3.

**Exemplo**

    usuario@usuario:~$ chmod 321 texto.txt
    usuario@usuario:~$ ls -l

**Resultado:**

    --wx-w---x  1 spike spike    5 Dec 19 14:47  hello.txt

Veja que com esse comando eu defini para que o usuario tenha permissão apenas de escrever e executar, o grupo apenas de escrever e outros apenas de excutar

# 05 - Gerenciamento de permissões Linux

Aprender sobre permissões de arquivos e diretórios é fundamental para
manter a segurança da sua máquina. Antes de mudá-las, é preciso entender
como elas funcionam.

## O que são permissões no Linux?

As permissões definem o que cada entidade pode fazer com um arquivo ou
diretório. As entidades são três: o *usuário* (dono), o *grupo* e os
*outros*.

## Quais são essas permissões?

Existem três permissões: *ler* (`r`), *escrever* (`w`) e *executar*
(`x`). Para ver as permissões de cada arquivo, usamos o `ls -l`.

**Exemplo:**

    usuario@usuario:~$ ls -l

**Resultado:**

    drwxrwxr-x  2 usuario grupo 4096 Jun 23 15:12  Musicas
    -rw-rw-r--  1 usuario grupo    5 Dec 19 14:47  texto.txt

Lendo a linha de `texto.txt`, da esquerda para a direita:

- O primeiro caractere (`-`) mostra o tipo: `-` é arquivo e `d` é diretório.
- Os três seguintes (`rw-`) são as permissões do usuário (dono).
- Os três do meio (`rw-`) são as permissões do grupo.
- Os três últimos (`r--`) são as permissões dos outros.
- Depois vêm a quantidade de links (`1`), o dono (`usuario`), o grupo
  (`grupo`), o tamanho em bytes (`5`), a data e hora da última
  modificação (`Dec 19 14:47`) e o nome do arquivo (`texto.txt`).

Um `-` no lugar da letra significa que aquela permissão não existe.

## chmod

Altera as permissões de arquivos e diretórios. Na forma numérica, cada
permissão tem um valor: `r` vale 4, `w` vale 2 e `x` vale 1. A soma desses
valores define o que cada entidade pode fazer.

São três dígitos, na ordem *usuário, grupo, outros*. Por exemplo,
`chmod 777` dá todas as permissões (4+2+1) aos três, e `chmod 000` não dá
nenhuma a ninguém.

**Atenção**

Utilizar chmod 777 libera todas as permissões para qualquer um e pode trazer
riscos a maquina, recomendo não utilizar em pastas importantes. 

**Exemplo:**

    usuario@usuario:~$ chmod 321 texto.txt
    usuario@usuario:~$ ls -l texto.txt

**Resultado:**

    --wx-w---x  1 usuario grupo    5 Dec 19 14:47  texto.txt

Aqui, o `3` (2+1) dá ao usuário permissão de escrever e executar, o `2`
dá ao grupo apenas escrever, e o `1` dá aos outros apenas executar.

## chown

Altera o dono e o grupo de um arquivo ou diretório. O formato é
`dono:grupo`, separados por `:`. Também é possível mudar só o dono
(`chown teste`) ou só o grupo (`chown :sudo`).

Como mudar o dono exige permissão de administrador, o comando precisa do
`sudo`, que executa o comando como root (super-usuário).

No exemplo, imagine que existe um usuário chamado `teste` e que o grupo
será o `sudo`, que é o grupo dos usuários autorizados a executar comandos
como root. Isso só define o grupo dono do arquivo, e não dá poderes de
administrador a ele.

**Exemplo:**

    usuario@usuario:~$ sudo chown teste:sudo texto.txt
    usuario@usuario:~$ ls -l texto.txt

**Resultado:**

    --wx-w---x  1 teste sudo    5 Dec 19 14:47  texto.txt

**Atenção**

Depois do `chown`, você deixa de ser o dono do arquivo e não consegue
mais alterar as permissões dele com `chmod` sem usar `sudo`.

## umask

Define as permissões padrão dos arquivos e diretórios que você criar
depois. Funciona de forma parecida com o `chmod`, mas *subtraindo*: o
sistema parte de uma base e desconta o valor do `umask`. A base é `666`
para arquivos e `777` para diretórios. Por segurança, arquivos novos nunca
nascem com permissão de execução, e só os diretórios partem do `777`.

Por exemplo, o valor padrão costuma ser `002`, que tira apenas a permissão
de escrita dos outros. Assim, arquivos novos nascem com `664` (666 - 002)
e diretórios com `775` (777 - 002). Já o `umask 777` tira todas as
permissões, e o `umask 000` não tira nenhuma (arquivos nascem com `666` e
diretórios com `777`).

Rodando só `umask`, você vê o valor atual.

**Exemplo:**

    usuario@usuario:~$ umask 777
    usuario@usuario:~$ touch textoteste.txt
    usuario@usuario:~$ ls -l textoteste.txt

**Resultado:**

    ---------- 1 usuario grupo 0 Dec 19 19:10 textoteste.txt

Para voltar ao padrão, rode `umask 002` (ou o valor que apareceu antes do
teste).

**Atenção**

O `umask` só afeta arquivos criados depois da mudança, e vale apenas
para o terminal em uso. Ao fechar o terminal, ele volta ao valor padrão.
Para torná-lo permanente, é preciso configurá-lo em arquivos como o
`~/.bashrc`.