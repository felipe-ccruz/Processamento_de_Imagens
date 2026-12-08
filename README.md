# Processamento de Imagens — CC8NA (2026.2)

**Aluno:** Felipe Cruz

Atividades da disciplina, organizadas em ordem cronológica. Cada pasta contém o notebook (`.ipynb`) e as imagens usadas ou geradas.

| Pasta | Atividade | Conteúdo |
|---|---|---|
| [01_Espacos_de_Cores](01_Espacos_de_Cores) | Espaços de cores | Operações aritméticas com pixels e conversões BGR → RGB, HSV e tons de cinza |
| [02_Quantizacao](02_Quantizacao) | Quantização de imagens | Quantização em 1, 2, 4 e 8 bits com NumPy (`quantizacao.png`) |
| [03_Operacoes_Geometricas](03_Operacoes_Geometricas) | Operações geométricas | Translação, escalamento e espelhamento implementados pixel a pixel |
| [04_Histogramas_e_Transformacoes_de_Intensidade](04_Histogramas_e_Transformacoes_de_Intensidade) | PBL — Diagnóstico por histogramas | Negativo digital, limiarização, correção gamma, equalização, expansão de contraste e quantização em 16, 8 e 4 níveis |
| [05_Correcao_de_Exposicao](05_Correcao_de_Exposicao) | Correção de exposição | Diagnóstico pelo histograma de fotos escura, bem exposta e clara, e correção com gamma e expansão de contraste |
| [06_Filtros_Lineares_e_Nao_Lineares](06_Filtros_Lineares_e_Nao_Lineares) | Filtros lineares e não-lineares | Convolução manual e filtros de média, mediana, moda e máxima, sem funções do OpenCV |
| [07_Segmentacao](07_Segmentacao) | Segmentação | Limiarização global, de Otsu e adaptativa das moedas do `skimage`, sem funções do OpenCV |

As atividades 01 e 03 foram desenvolvidas ao vivo em sala, no Google Colab.

**Bibliotecas:** NumPy, OpenCV (`cv2`), Matplotlib e scikit-image.
