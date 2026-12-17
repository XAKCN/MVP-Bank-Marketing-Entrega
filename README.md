# MVP — Bank Marketing

Análise exploratória e pré-processamento de contatos de campanhas telefônicas de um banco português. O objetivo é investigar a adesão a depósitos a prazo e preparar uma base para classificação binária futura. Este MVP não treina um modelo.

## Arquivos

- [Notebook da entrega](MVP_Bank_Marketing.ipynb): hipóteses, análise, decisões D1–D3, conclusão e declaração de uso de IA.
- [bank-full.csv](bank-full.csv): arquivo original da UCI, com 45.211 linhas e 17 colunas.
- [bank-names.txt](bank-names.txt): documentação original distribuída com o dataset.

## Reprodução

Abra [o notebook da disciplina no Google Colab](https://colab.research.google.com/drive/1NKjyrcw9i6YaDA3fOKz2_jDLsXx-NA80?usp=sharing) e execute as células em ordem em uma sessão nova. O notebook baixa o ZIP oficial da UCI se não houver um `bank-full.csv` no diretório de trabalho, sem credenciais do aluno. Ambos os caminhos conferem o SHA-256:

```text
d1513ec63b385506f7cfce9f2c5caa9fe99e7ba4e8c3fa264b3aaf0f849ed32d
```

A primeira célula imprime a versão do Python e das bibliotecas utilizadas: pandas, NumPy, Matplotlib, seaborn e scikit-learn.

## Fonte dos dados

Moro, S., Rita, P., & Cortez, P. (2014). [Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank%2Bmarketing). UCI Machine Learning Repository. DOI [10.24432/C5K306](https://doi.org/10.24432/C5K306). Dados disponibilizados pela UCI sob CC BY 4.0.
