# Lista de nós

Nos campos de objeto, deixar vazio significa o próprio objeto. Fios de valor podem substituir os números digitados.

Em **Mover**, **Girar** e **Escalar**, o campo **Valor** aceita `automático`, `1 vez` ou `por segundo`. No automático, o valor é por segundo em eventos contínuos e aplicado uma vez nos demais.

![Exemplo de nós: andar com D e criar esferas com Espaço](../assets/editor-nos-exemplo.png)

## Eventos

| Nó | Quando dispara |
| --- | --- |
| Ao iniciar | No início |
| Sempre | Todo quadro |
| Tecla segurada | Enquanto a tecla está pressionada |
| Tecla apertada | No momento em que é pressionada |
| Tecla solta | No momento em que é solta |
| A cada | Repetidamente, no intervalo em segundos |
| Ao colidir | Ao começar a encostar (campo **Com**: nome; vazio = qualquer um) |
| Ao parar de colidir | Ao deixar de encostar |
| Ao apagar | Quando o objeto é apagado |
| Clicou nele | Clique no objeto |
| Clique | Clique em qualquer lugar |

## Objeto

| Nó | O que faz |
| --- | --- |
| Mover, Girar, Escalar | Soma à posição, rotação ou escala |
| Definir propriedade | Troca o valor de uma propriedade |
| Somar na propriedade | Soma o valor por segundo em eventos contínuos |
| Criar cópia | Copia um objeto, com deslocamento em relação a este |
| Criar forma | Cria uma forma próxima a este objeto |
| Criar prefab | Cria um prefab próximo a este objeto |
| Apagar | Apaga o objeto |
| Tocar som, Parar som | Controla o Som 3D |
| Definir etiqueta | Troca a etiqueta |

## Física

| Nó | O que faz |
| --- | --- |
| Definir velocidade | Define a velocidade (Corpo Rígido) |
| Aplicar força | Força contínua (Corpo Rígido) |
| Aplicar impulso | Impulso único (Corpo Rígido) |
| Andar (personagem) | Anda em X e Z |
| Pular | Pula, se estiver no chão |
| No chão? | Informa se o personagem está no chão |
| Lançar raio | Procura um objeto em uma direção |
| Tem etiqueta? | Compara a etiqueta |
| Velocidade | Lê a velocidade em um eixo |

## Jogo

| Nó | O que faz |
| --- | --- |
| Câmera | Coloca a câmera a uma distância do objeto, olhando para ele |
| Escrever | Texto na tela |
| Mensagem | Mostra uma mensagem |
| Cor de fundo | Troca a cor de fundo |
| Reiniciar | Reinicia o jogo |

## Lógica

| Nó | O que faz |
| --- | --- |
| Se | Segue um de dois caminhos |
| Repetir | Repete um número de vezes |
| Enquanto | Repete enquanto a condição for verdadeira |
| Esperar | Continua a sequência depois do tempo |
| Para cada objeto | Repete para cada objeto com o nome (vazio = todos) |
| Executar uma vez | Dispara quando a condição fica verdadeira; rearma quando fica falsa |
| Código Lua | Executa código escrito à mão |
| Comentário, Grupo | Organizam o grafo, sem executar nada |

## Valores

| Nó | Resultado |
| --- | --- |
| Valor | Um número ou fórmula |
| Conta | `+ - * / % ^` |
| Comparar | `== ~= < > <= >=` |
| E / Ou, Não | Operações lógicas |
| Propriedade | Lê uma propriedade de um objeto |
| Tocando? | Se está encostando |
| Tecla? | Se a tecla está pressionada |
| Distância | Distância até outro objeto |
| Aleatório | Número entre dois valores |
| Mouse | Posição ou movimento do mouse |
| Tempo | Segundos de jogo |

## Variáveis

| Nó | O que faz |
| --- | --- |
| Definir variável | Troca o valor |
| Somar na variável | Soma o valor por segundo em eventos contínuos |
| Variável | Lê o valor |

## Funções

| Nó | O que faz |
| --- | --- |
| Chamar função | Executa uma função de nós |
| Resultado da função | Usa um dos valores devolvidos |
| Retornar | Devolve um ou mais valores |
| Parâmetro | Lê um valor recebido pela função |
