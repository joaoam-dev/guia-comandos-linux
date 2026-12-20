# 02 - Manipulação e criação de arquivos e pastas

Saber manipular arquivos é essencial para quem usa o terminal com
frequência. Os comandos são:

## touch

Cria um arquivo vazio, de qualquer tipo (texto, scripts, configurações).
Se o arquivo já existir, apenas atualiza a data de modificação dele.

**Exemplo:**

    usuario@usuario:~$ touch texto.txt
    usuario@usuario:~$ ls

**Resultado:**

    texto.txt

## rm

Remove arquivos. Para remover diretórios, é preciso usar flags, como
`rm -r` (remove a pasta e tudo dentro dela) ou `rm -rf` (faz o mesmo,
mas sem pedir confirmação).

**Atenção**

O `rm` não tem lixeira nem desfazer. O `rm -rf` é especialmente
perigoso: um caminho digitado errado pode apagar arquivos importantes
ou até comprometer o sistema operacional. Confira sempre o que está
escrevendo antes de apertar Enter.

**Exemplo:**

    usuario@usuario:~$ ls
    arquivo.txt  texto.txt
    usuario@usuario:~$ rm arquivo.txt
    usuario@usuario:~$ ls

**Resultado:**

    texto.txt

## mkdir

Cria diretórios. Você escreve o comando seguido do nome do diretório.

**Exemplo:**

    usuario@usuario:~$ mkdir caixa
    usuario@usuario:~$ ls

**Resultado:**

    Jogos  Musicas  caixa

## rmdir

Remove diretórios, mas apenas vazios. Para diretórios com arquivos,
use o `rm -r`, citado anteriormente.

**Exemplo:**

    usuario@usuario:~$ rmdir caixa
    usuario@usuario:~$ ls

**Resultado:**

    Jogos  Musicas

## nano

Não é um comando de manipulação de arquivos, mas é muito usado para
escrever e gravar conteúdo dentro deles, como textos e scripts. Ao ser
executado, abre uma interface própria dentro do terminal.

**Exemplo:**

    usuario@usuario:~$ nano texto.txt

A interface abre com atalhos próprios na parte de baixo da tela, como
`Ctrl + O` para salvar e `Ctrl + X` para sair.