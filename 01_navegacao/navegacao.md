# 01 - Localização e navegação de arquivos

Saber se localizar e navegar entre diretórios é um dos primeiros passos e
é fundamental para entender como o terminal funciona. Por isso, começarei
com os comandos básicos para se acostumar com o terminal.

## pwd

Exibe em qual diretório você está no momento, mostrando o caminho
completo, da raiz (`/`) até o diretório atual.

**Exemplo:**

    usuario@usuario:~/Musicas$ pwd

**Resultado:**

    /home/usuario/Musicas

## ls

Lista as pastas e os arquivos do diretório em que você está. Por exemplo,
se você está na pasta `Musicas`, o `ls` mostra os estilos musicais ou as
músicas disponíveis nela.

**Exemplo:**

    usuario@usuario:~/Musicas$ ls

**Resultado:**

    Romanticas  Rap  Sertanejo  Forro

## cd

Usado para ir para outro diretório. Também é possível entrar em várias
pastas em sequência, desde que o caminho esteja correto, por exemplo
`cd Musicas/Rap`.

**Exemplo:**

    usuario@usuario:~/Musicas$ cd Rap
    usuario@usuario:~/Musicas/Rap$ ls

**Resultado:**

    rap1.mp3  rap2.mp3  rap3.mp3