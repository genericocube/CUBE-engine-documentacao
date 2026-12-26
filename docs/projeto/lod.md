# LOD (nível de detalhe)

O **Grupo LOD** troca o modelo por versões mais leves conforme ele ocupa menos espaço na tela, para melhorar o desempenho.

## Gerar automaticamente

1. Crie um **objeto vazio** e coloque o modelo `.glb` **como filho** dele (arraste na Hierarquia).
2. Selecione o objeto vazio e adicione o componente **Grupo LOD**.
3. Ajuste o **Detalhe %** de cada nível, se quiser.
4. Clique em **Gerar LOD automático**.

Os níveis são criados como filhos, com os nomes terminando em `LOD1` e `LOD2`.

![Grupo LOD com os níveis gerados](../assets/lod-gerado.png)

O Detalhe % controla a qualidade da simplificação, não a porcentagem exata de triângulos. Uma mudança nele só vale ao gerar de novo.

## Campos

| Campo | O que faz |
| --- | --- |
| Abaixo de (% tela) | O nível passa a valer quando o objeto ocupa menos que isso da altura da tela |
| Detalhe % | Qualidade usada ao gerar o nível |
| Some abaixo de (%) | Deixa de desenhar o objeto; 0 nunca some |

A barra colorida mostra os níveis e a posição da câmera. Arraste as bordas para mudar os limites; o botão direito insere ou apaga um nível.

## LOD feito à mão

Em **Avançado**, arraste objetos filhos do grupo para cada nível. **Tamanho do objeto** é a medida usada no cálculo, e **Recalcular tamanho** a atualiza.
