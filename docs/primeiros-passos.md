# Primeiros passos

Neste guia você cria um projeto, monta uma cena simples e move um cubo com um roteiro.

## 1. Baixar e abrir

Baixe a engine na [página do itch.io](https://generico-cube.itch.io/cube-engine) e abra o programa.

## 2. Criar um projeto

Na tela inicial, clique em **+ Novo projeto** e escolha onde a pasta ficará. O projeto nasce com as pastas `cenas`, `roteiros` e `arquivos`.

## 3. Montar a cena

Na Hierarquia, clique com o botão direito e use o menu **Criar**:

1. **Objetos 3D**: adicione um cubo.
2. **Câmera**: adicione a câmera do jogo, caso a cena ainda não tenha uma.
3. **Luz**: opcional. Sem nenhuma luz, os objetos aparecem com cor chapada.

A câmera olha para o lado **-Z** dela.

## 4. Criar o roteiro

Crie um roteiro, anexe-o ao cubo pela seção **Roteiros** do Inspetor e escreva:

```lua
speed = 3

function update(self, dt)
  if key_down("d") then
    self.x = self.x + speed * dt
  end
  if key_down("a") then
    self.x = self.x - speed * dt
  end
end
```

![Roteiro no editor](assets/editor-roteiro-exemplo.png)

`dt` é o tempo do último quadro. Multiplicar por ele mantém a mesma velocidade em qualquer FPS.

## 5. Jogar

Salve com **Ctrl + S** e pressione **F5**. Use **A** e **D** para mover o cubo.

## Próximos passos

- [API Lua](logica/api-lua.md)
- [Lista de nós](logica/nos.md)
