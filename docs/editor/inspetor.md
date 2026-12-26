# Inspetor

O **Inspetor** mostra as propriedades do objeto selecionado e permite configurar seus componentes.

![Inspetor sem objeto selecionado](../assets/inspetor-sem-selecao.png)

## Transformar

Os campos de transformação permitem ajustar posição, rotação e escala nos eixos X, Y e Z. Na interface atual, os valores numéricos são ajustados arrastando os campos.

![Campos de transformação](../assets/transformacao.png)

## Filtro e renderização de malha

O **Filtro de malha** define a malha do objeto. O **Renderizador de malha** controla como essa malha é apresentada. Ao adicionar um Filtro de malha, o Renderizador também é criado automaticamente.

![Filtro de malha](../assets/filtro-de-malha.png)

![Renderizador de malha](../assets/renderizador-de-malha.png)

## Outros componentes

Cada componente aparece em uma seção própria. O cabeçalho permite expandir ou recolher suas opções; alguns componentes também têm um controle para ativá-los ou desativá-los.

### Física

![Colisor em formato de caixa](../assets/componente-colisor-caixa.png)

![Rigidbody](../assets/componente-corpo-rigido.png)

![Static Body](../assets/componente-corpo-estatico.png)

### Câmera e interface

![Componente Câmera](../assets/componente-camera.png)

![Componente Canvas](../assets/componente-canvas.png)

![Elemento de interface de texto](../assets/interface-texto.png)

![Elemento de interface de imagem](../assets/interface-imagem.png)

![Elemento de interface de imagem animada](../assets/interface-imagem-animada.png)

### Iluminação

![Luz ambiente](../assets/componente-luz-ambiente.png)

![Luz pontual](../assets/componente-luz-ponto.png)

![Luz direcional do Sol](../assets/componente-luz-sol.png)

![Luz Spot](../assets/componente-luz-spot.png)

### Áudio

![Som 3D](../assets/componente-som-3d.png)

![Ouvinte de áudio](../assets/componente-ouvinte.png)

## Roteiros e nós

A seção **Roteiros** permite associar arquivos `.roteiro` ou `.nos` ao objeto. O botão **Abrir** abre o arquivo selecionado para edição; o botão **...** permite escolher outro arquivo. É possível adicionar mais de um roteiro ou grafo ao mesmo objeto.

![Roteiros associados ao objeto](../assets/roteiros-no-inspetor.png)

## Modelos e materiais

Quando o Filtro de malha usa um arquivo `.glb`, o Inspetor mostra os espaços de materiais do modelo. Os materiais importados são somente leitura. Use **Extrair materiais** para criar arquivos `.material` editáveis no projeto.

Veja o significado de cada campo em [Componentes](componentes.md).
