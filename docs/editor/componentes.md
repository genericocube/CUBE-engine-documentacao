# Campos dos componentes

Referência do que cada campo faz. Para ver a aparência de cada componente, consulte o [Inspetor](inspetor.md).

## Filtro de malha

| Campo | O que faz |
| --- | --- |
| Malha | Forma pronta ou um arquivo `.glb` do projeto |
| Forma | Cubo, Esfera, Cilindro, Cone, Pirâmide, Cápsula ou Plano |

## Renderizador de malha

| Campo | O que faz |
| --- | --- |
| Estilo | Sólido, Com contorno ou Só linhas |
| Receber luz | Desligado, o objeto usa cor chapada |
| Projetar sombra | O objeto aparece na sombra do Sol |
| Receber sombra | O objeto mostra sombras sobre si |
| Material | Material da cena ou um arquivo `.material` |

As sombras são ligadas na janela **Projeto**. Materiais que vêm de um `.glb` não podem ser editados diretamente.

## Colisor

| Campo | O que faz |
| --- | --- |
| Forma | Caixa, Esfera, Cápsula ou Malha convexa |
| Centro, Rotação | Ajustam o colisor em relação ao objeto |
| Tamanho | Dimensões da caixa |
| Raio, Altura, Eixo | Dimensões e direção das formas arredondadas |

## Superfície

| Campo | O que faz |
| --- | --- |
| Atrito | Resistência ao deslizar |
| Elasticidade | Quanto o objeto quica, de 0 a 1 |

## Rigidbody

| Campo | O que faz |
| --- | --- |
| Massa | Peso do corpo |
| Arrasto | Freia o movimento |
| Arrasto angular | Freia a rotação |
| Usar gravidade | O corpo cai |
| Cinemático | É movido por nós ou Lua: empurra os outros e não é empurrado |
| Det. contínua | Evita que objetos rápidos atravessem outros |
| Interpolar | Suaviza o movimento entre os passos da física |
| Congelar posição / rotação | Trava os eixos escolhidos |

## Controlador de Personagem

| Campo | O que faz |
| --- | --- |
| Raio, Altura, Centro | Formato da cápsula do personagem |
| Degrau | Altura que ele sobe sem pular |
| Rampa máxima | Inclinação máxima que consegue subir, em graus |
| Usar gravidade | O personagem cai |

## Câmera

| Campo | O que faz |
| --- | --- |
| Projeção | Perspectiva ou Ortográfica |
| Campo | Ângulo de visão (perspectiva) |
| Altura | Altura da área visível (ortográfica) |
| Perto, Longe | Distâncias mínima e máxima desenhadas |
| Principal | É a câmera usada pelo jogo |

## Luz

| Campo | O que faz |
| --- | --- |
| Tipo | Ponto, Direcional (sol), Ambiente ou Spot |
| Cor, Intensidade | Cor e força da luz |
| Alcance | Distância em que a luz chega a zero (Ponto e Spot) |
| Ângulo | Abertura do cone (Spot) |

## Som 3D

| Campo | O que faz |
| --- | --- |
| Áudio | Arquivo de som |
| Volume, mínimo, máximo | Volume base e seus limites |
| Som 3D | O volume e o lado dependem da posição |
| Distância mín. / máx. | Faixa em que o volume diminui |
| Atenuação | Linear ou Logarítmica |
| Repetir | Toca em ciclo |
| Tocar ao iniciar | Começa junto com o jogo |

Para ouvir o som espacial, a cena precisa de um objeto com **Audio Listener**.

## Canvas

| Campo | O que faz |
| --- | --- |
| Modo de escala | Pixels constantes ou Escalar com a tela |
| Largura ref., Altura ref. | Tela usada como base para escalar |
| Equilíbrio | 0 acompanha a largura; 1, a altura |
| Ordem | O maior valor é desenhado por cima |

## Elemento de interface

Precisa estar dentro de um Canvas.

| Campo | O que faz |
| --- | --- |
| Tipo | Texto, Imagem ou Imagem animada |
| Âncora | Ponto do pai usado como referência, ou Esticar |
| Posição, Largura, Altura | Lugar e tamanho, em pixels |
| Margem | Substitui a posição quando a âncora é Esticar |
| Pivô X, Pivô Y | Ponto do próprio elemento usado no alinhamento |
| Botão | O elemento pode ser clicado no jogo |
| Cor, Opacidade | Tom e transparência |
| Texto, Tamanho da fonte, Alinhamento | Opções de texto |
| Imagem, Manter proporção, Suavizar | Opções de imagem |
| Colunas, Linhas, Quadros/s, Tocando | Opções de animação; um GIF usa os próprios quadros |

## Componentes que não combinam

- **Câmera** com Filtro ou Renderizador de malha, Colisor, Rigidbody ou Static Body.
- **Static Body** com Rigidbody.
- **Controlador de Personagem** com Colisor, Rigidbody, Static Body ou Câmera.
- **Canvas** e **Elemento de interface** com componentes do mundo 3D.
