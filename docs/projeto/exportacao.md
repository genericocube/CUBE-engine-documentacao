# Exportar o jogo

A aba **Exportar** gera um único `.exe` para Windows com o seu jogo. Exportar para Linux ainda não é possível.

Na mesma aba dá para escolher o **ícone** do jogo (PNG).

## O que entra no jogo

Depois de exportar, o arquivo `relatorio_exportacao.txt`, na pasta do projeto, lista o que entrou e o que ficou de fora.

Para mudar isso, crie um `exportar.txt` na pasta do projeto, com uma regra por linha:

- `- pasta` deixa algo de fora;
- `+ arquivo` inclui um arquivo.

## Proteção

- Os arquivos do jogo vão cifrados, com uma chave diferente para cada jogo.
- Roteiros e nós vão compilados, não como texto.
- Se o conteúdo do pacote for alterado, o jogo avisa e não o usa.

Nenhuma proteção é impossível de quebrar: ela dificulta copiar e alterar o seu jogo.
