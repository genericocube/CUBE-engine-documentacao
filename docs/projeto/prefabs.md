# Prefabs

Um prefab é um objeto, com os filhos, salvo em um arquivo `.prefab` para ser reutilizado.

## Criar e usar

1. **Criar:** arraste o objeto da Hierarquia até o painel Arquivos.
2. **Colocar na cena:** arraste o `.prefab` para a cena, ou clique nele com o botão direito e escolha **Colocar na cena**.
3. **Editar:** dê duplo clique no `.prefab`, faça as mudanças, salve e clique em **Voltar**.

![Prefab criado, com os botões no Inspetor](../assets/prefab-criado.png)

Na Hierarquia, as cópias aparecem em azul. Se o arquivo sumir, aparecem em vermelho.

## Mudanças nas cópias

Cada cópia guarda as próprias mudanças. Quando o prefab é atualizado, só muda o que a cópia não tinha alterado.

| Botão | O que faz |
| --- | --- |
| Aplicar | Grava a cópia no prefab; as outras recebem o que não mudaram |
| Reverter | Volta ao prefab, mantendo o nome e a posição do objeto principal |
| Desvincular | Transforma a cópia em um objeto comum |

## Prefab dentro de prefab

**Aplicar** grava no prefab de fora. **Aplicar em (nome)** grava no de dentro. Um prefab não pode conter a si mesmo.

## Criar durante o jogo

```lua
spawn("Inimigo.prefab", 0, 1, 0)
```
