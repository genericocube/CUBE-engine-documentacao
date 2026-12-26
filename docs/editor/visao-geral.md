# Visão geral do editor

O editor reúne a Hierarquia, a visualização 3D, o Inspetor e o explorador de arquivos do projeto. A imagem abaixo mostra a disposição geral dessas áreas.

![Janela principal da CUBE Engine](../assets/editor-completo.png)

## Áreas principais

| Área | Para que serve |
| --- | --- |
| Hierarquia | Exibe os objetos da cena em uma árvore e permite organizá-los. |
| Visualização 3D | Mostra a cena e permite selecionar e transformar objetos. |
| Inspetor | Exibe as propriedades e os componentes do objeto selecionado. |
| Arquivos | Mostra os arquivos e as pastas do projeto. |

## Fluxo básico

1. Abra ou crie um projeto.
2. Abra uma cena existente ou crie uma nova.
3. Adicione objetos pela Hierarquia.
4. Selecione um objeto para editar suas propriedades no Inspetor.
5. Salve a cena com **Ctrl + S**.
6. Use **F5** para iniciar ou parar o jogo.

## Câmera do editor e câmera do jogo

A câmera usada para navegar pela visualização 3D é independente da câmera usada pelo jogo. Para definir a câmera do jogo, adicione o componente **Câmera** a um objeto e marque-o como principal no Inspetor.

## Atalhos

| Tecla | Ação |
| --- | --- |
| Botão direito + WASD/QE | Mover a câmera do editor |
| W | Ferramenta de mover |
| E | Ferramenta de girar |
| R | Ferramenta de escalar |
| X | Alternar entre espaço global e local |
| F | Focar o objeto selecionado |
| Ctrl + S | Salvar |
| Ctrl + Z | Desfazer |
| Ctrl + Y | Refazer |
| Ctrl + D | Duplicar o objeto selecionado |
| Delete | Apagar o objeto selecionado |
| F5 | Iniciar ou parar o jogo |
