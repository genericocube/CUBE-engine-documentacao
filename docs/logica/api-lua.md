# API Lua

Os roteiros são escritos em Lua, com nomes em inglês. Cada roteiro de cada objeto tem o seu próprio ambiente, e `self` é o objeto que o possui.

## Eventos

Declare apenas as funções que for usar.

| Função | Quando roda |
| --- | --- |
| `start(self)` | No início do jogo ou quando o objeto é criado |
| `update(self, dt)` | Todo quadro |
| `on_click(self)` | Ao clicar no objeto |
| `on_any_click(self)` | Ao clicar em qualquer lugar |
| `on_collision(self, other)` | Ao começar a encostar em outro |
| `on_collision_end(self, other)` | Ao parar de encostar |
| `on_destroy(self)` | Ao ser apagado |

Colisões exigem o componente **Colisor**.

## Objetos

### Propriedades

| Propriedade | Significado |
| --- | --- |
| `x`, `y`, `z` | Posição |
| `rx`, `ry`, `rz` | Rotação |
| `sx`, `sy`, `sz` | Escala |
| `r`, `g`, `b` | Cor |
| `visible` | Mostra ou esconde |
| `name` | Nome (somente leitura) |
| `exists` | `false` se o objeto já foi apagado (somente leitura) |
| `tag` | Etiqueta |
| `shape` | `cube`, `sphere`, `cylinder`, `cone`, `pyramid`, `capsule` ou `plane` |
| `model` | Arquivo `.glb`; `""` volta à forma pronta. Exige Filtro de malha |
| `style` | 0 sólido, 1 com contorno, 2 só linhas |
| `vx`, `vy`, `vz` | Velocidade (Corpo Rígido) |
| `grounded` | Está no chão (Controlador de Personagem, somente leitura) |
| `volume` | Volume (Som 3D) |
| `text`, `playing` | Texto e animação (elementos de interface) |

Você também pode criar campos próprios: `self.vida = 3`.

### Métodos

Use `:` para chamar.

| Método | O que faz |
| --- | --- |
| `move(x, y, z)` | Soma à posição |
| `rotate(x, y, z)` | Soma à rotação |
| `clone(x, y, z)` | Cria uma cópia nessa posição e a devolve |
| `destroy()` | Apaga o objeto |
| `distance(outro)` | Distância até outro objeto |
| `touching(nome ou objeto)` | Primeiro objeto encostado, ou `nil`. O argumento é opcional |
| `add_force(x, y, z)` | Força contínua (Corpo Rígido) |
| `add_impulse(x, y, z)` | Impulso único (Corpo Rígido) |
| `walk(x, z)` | Anda nessa velocidade (Controlador de Personagem) |
| `jump(velocidade)` | Pula, se estiver no chão (Controlador de Personagem) |
| `play()`, `stop()` | Toca ou para o som (Som 3D) |

## Funções

### Buscar e criar

| Função | O que faz |
| --- | --- |
| `find(nome)` | Objeto com esse nome, ou `nil` |
| `find_tag(etiqueta)` | Lista dos objetos com a etiqueta |
| `objects()` | Lista de todos os objetos |
| `create(forma, x, y, z)` | Cria uma forma |
| `spawn(prefab, x, y, z)` | Cria uma cópia de um `.prefab` |
| `raycast(x, y, z, dx, dy, dz, distancia)` | Devolve `objeto, px, py, pz, distancia`, ou `nil` |

### Entrada

| Função | O que faz |
| --- | --- |
| `key_down(tecla)` | Tecla segurada |
| `key_pressed(tecla)` | Tecla apertada neste quadro |
| `key_released(tecla)` | Tecla solta neste quadro |
| `mouse()` | Posição `x, y` do mouse |
| `mouse_delta()` | Movimento `dx, dy` do mouse |
| `clicked()` | Houve clique neste quadro |

Teclas aceitas: `a` a `z`, `0` a `9`, `space`, `up`, `down`, `left`, `right`, `enter`, `shift`, `ctrl`.

### Jogo

| Função | O que faz |
| --- | --- |
| `time()` | Tempo de jogo em segundos |
| `after(segundos, funcao)` | Roda a função uma vez depois do tempo |
| `every(segundos, funcao)` | Repete a função a cada intervalo |
| `write(x, y, ...)` | Escreve um texto na tela |
| `print(...)` | Mostra uma mensagem |
| `camera(x, y, z, alvo_x, alvo_y, alvo_z)` | Posiciona a câmera e define para onde olha |
| `background(r, g, b)` | Cor de fundo (0 a 255) |
| `restart()` | Reinicia o jogo |
| `call_nodes(funcao, valor)` | Chama uma função feita com nós |
| `require(arquivo)` | Carrega outro roteiro e devolve o que ele retornar |

## Dados compartilhados

- `vars.nome`: variáveis da cena, as mesmas dos nós.
- `game`: tabela comum a todos os objetos.

## Exemplos

### Girar

```lua
function update(self, dt)
  self:rotate(0, 90 * dt, 0)
end
```

### Coletar uma moeda

Coloque no jogador. Ele e as moedas precisam de Colisor, e as moedas, da etiqueta `moeda`.

```lua
vars.pontos = 0

function on_collision(self, other)
  if other.tag == "moeda" then
    other:destroy()
    vars.pontos = vars.pontos + 1
  end
end

function update(self, dt)
  write(20, 20, "Pontos:", vars.pontos)
end
```

### Criar objetos com o tempo

```lua
function start(self)
  every(1, function()
    local ball = create("sphere", math.random(-4, 4), 6, 0)
    after(3, function()
      if ball.exists then ball:destroy() end
    end)
  end)
end
```

### Personagem

Exige o componente **Controlador de Personagem**.

```lua
function update(self, dt)
  local x = 0
  if key_down("a") then x = -4 end
  if key_down("d") then x = 4 end
  self:walk(x, 0)
  if key_pressed("space") then self:jump(5) end
end
```

### Módulo

`roteiros/util.roteiro`:

```lua
local util = {}
function util.clamp(v, min, max)
  return math.max(min, math.min(max, v))
end
return util
```

Em outro roteiro:

```lua
local util = require("roteiros/util.roteiro")

function update(self, dt)
  self.x = util.clamp(self.x, -5, 5)
end
```

## Limites de segurança

- As bibliotecas `io` e `os` não existem, assim como `dofile` e `loadfile`.
- Um laço sem fim é interrompido com um erro.
- `create`, `clone` e `spawn` deixam de criar quando a cena chega a 2000 objetos.
