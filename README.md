# Tapei IA

Programa para Windows que encontra buracos em fotos de ruas e indica quais precisam de reparo primeiro.

Você envia as fotos, a IA marca os buracos e, com a localização na via, o tamanho e a profundidade de cada um,
o programa calcula o nível de reparo. As fotos e os registros ficam no seu computador.

> Projeto em desenvolvimento. Este repositório traz só a apresentação; o código é privado.

## O que faz

- **Encontra buracos** nas fotos e permite corrigir a IA: marcar o que ela não viu e apagar o que marcou errado.
- **Calcula a prioridade** do reparo, do nível Programado ao Emergencial.
- **Mostra no mapa** onde está cada buraco. Fotos com GPS entram sozinhas.
- **Acompanha o reparo**: novo, agendado ou reparado.
- **Gera uma planilha** para abrir no Excel.
- **Estima tamanho e posição na faixa** quando a foto vem de uma câmera fixa no veículo. Essa estimativa ainda não
  foi conferida com medidas reais na rua.

## Como a prioridade é calculada

Cada buraco recebe de 1 a 3 pontos em três critérios:

| Critério | 1 ponto | 2 pontos | 3 pontos |
|---|---|---|---|
| Localização | Borda ou acostamento | Centro da faixa | Onde passam as rodas, ciclofaixa ou faixa de pedestre |
| Tamanho | Até 30 cm | De 30 a 60 cm | Mais de 60 cm |
| Profundidade | Até 2,5 cm | De 2,5 a 5 cm | Mais de 5 cm |

A soma define o nível:

| Soma | Nível |
|---|---|
| 3 ou 4 | 1. Programado |
| 5 ou 6 | 2. Prioritário |
| 7 ou 8 | 3. Urgente |
| 9 | 4. Emergencial |

## Resultados da IA

Medidos em 302 fotos brasileiras tiradas de um veículo, com 500 buracos no total:

| | Versão anterior | Versão atual |
|---|---|---|
| Buracos encontrados | 40% | **52%** |
| Marcações certas | 25% | **43%** |
| Fotos sem buraco com alguma marcação errada | 59 de 156 | 69 de 156 |

A versão atual encontra mais buracos e acerta mais, mas ainda deixa passar quase metade e dá alarme falso em mais
fotos sem buraco. Por isso, uma pessoa precisa conferir as fotos.

## Limites

- A profundidade é informada por uma pessoa, porque uma foto comum não mede profundidade.
- A IA vai pior em buracos fotografados muito de perto e em poças grandes.
- Rostos e placas de carros ainda não são borrados.
- O mapa precisa de internet. As fotos não são enviadas.

## Feito com

Python, Flask, ONNX Runtime, pywebview, Leaflet e OpenStreetMap. A IA roda no processador, sem precisar de placa de
vídeo.

## Créditos

A IA foi treinada a partir do [D-FINE](https://huggingface.co/ustc-community/dfine-small-obj365) (Apache 2.0) com fotos
das bases abaixo, todas [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). As fotos foram reduzidas e
só as marcações de buraco foram usadas.

- Borges, M. A.; Spanhol, F. [BR-AsPavDam: Urban asphalt defects dataset (Brazil)](https://doi.org/10.5281/zenodo.16291115), 2025.
- Passos, B. T.; Cassaniga, M. J.; Fernandes, A. M. R.; Medeiros, K. B.; Comunello, E.
  [Cracks and Potholes in Road Images](https://doi.org/10.17632/t576ydh9v8.4), 2020. Máscaras convertidas em caixas.
- Chen, H.; Tu, Z.; Zhao, Y.; Ye, J. [HRP4K](https://doi.org/10.5281/zenodo.17522874).
- Arya, D.; Maeda, H.; Ghosh, S. K.; Toshniwal, D.; Sekimoto, Y. [RDD2022](https://doi.org/10.6084/m9.figshare.21431547).
  Sem as fotos dos EUA.
- [Iraqi Road Damage Dataset (IRDD) v1.1](https://doi.org/10.5281/zenodo.24445093).
- [Pothole Road Video Sequence Dataset](https://doi.org/10.5281/zenodo.22643629).
