# Preço da gasolina em 2026: Bahia vs Brasil

Análise exploratória dos preços de revenda da gasolina comum no 1º semestre de 2026.

## Pergunta
Como o preço da gasolina evoluiu na Bahia em comparação com o Brasil, e quanto ele varia entre as cidades baianas?

## Dados
- Fonte: [Série histórica de preços de combustíveis – ANP (dados.gov.br)](https://dados.gov.br)
- Período: jan a jun/2026 | 27 estados | ~110 mil registros de gasolina comum
- O arquivo CSV não está neste repositório por causa do tamanho. Para reproduzir, baixe-o no portal acima.

## Método
- Limpeza: remoção de colunas vazias, conversão de preço e data
- Estatística: **mediana** (resistente a valores extremos)
- Rankings por cidade: apenas municípios com pelo menos 5 postos distintos

## Principais resultados
- O preço subiu em todas as regiões de fevereiro para março, mas o **Nordeste teve a maior alta (+6,6%)**; na Bahia foi de +8,6%.
- A Bahia chegou a ficar **12% acima da mediana nacional em abril** (R$ 7,49 vs R$ 6,69); em junho, 7,6%.
- Entre cidades baianas, a mediana vai de **R$ 6,69 (Paulo Afonso) a R$ 7,84 (Brumado)**.
- Na Bahia, bandeira branca não garantiu preço menor que as grandes bandeiras.

## Gráficos
![Bahia vs Brasil](grafico1_evolucao.png)
![Alta por região](grafico4_regioes.png)
![Cidades da Bahia](grafico3_cidades.png)

## Limitações
- Cada posto aparece em várias coletas, e algumas cidades têm amostra pequena.
- A análise descreve as variações, mas não identifica as causas.

## Tecnologias
Python, pandas, matplotlib (Google Colab)

## Notebook
[analise_gasolina_2026.ipynb](analise_gasolina_2026.ipynb)# analise-gasolina-bahia-2026
Análise do preço da gasolina na Bahia vs Brasil (jan-jun 2026) com dados da ANP
