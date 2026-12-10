# Teste A/B de cashback: crescimento x rentabilidade

Análise de um teste A/B em que três grupos de usuários receberam níveis diferentes de cashback durante 92 dias. A pergunta do case: **qual política de cashback vale mais a pena para o negócio?**

![Compradores, vendas e receita líquida por grupo](grafico_grupos.png)

## Principais resultados

| | Grupo 1 | Grupo 2 | Grupo 3 |
|---|---|---|---|
| Compradores | 9.633 | 10.814 (+12%) | 11.410 (+18%) |
| Vendas totais | 5,61 mi | 6,42 mi (+15%) | 6,79 mi (+21%) |
| Cashback / comissão | 37% | 51% | 66% |
| Receita líquida | 404,7 mil | 357,5 mil (−12%) | 264,3 mil (−35%) |
| Receita líquida por comprador | 42,01 | 33,06 | 23,16 |

- **Mais cashback trouxe mais compradores e vendas, mas sem evidência estatística.** Kruskal-Wallis e ANOVA sobre os valores diários dão p entre 0,06 e 0,13.
- **A queda na receita líquida é clara.** A diferença do Grupo 3 para os outros dois é significativa (p < 0,001).
- **Recomendação:** para rentabilidade, manter o cashback menor. Para aquisição, testar por mais tempo e acompanhar a retenção antes de escalar.

## O que tem no notebook

1. Tratamento dos dados: valores monetários em texto (`$1.358`) convertidos corretamente, com conferência contra os totais da planilha
2. Comparação entre os grupos (totais e médias diárias)
3. Receita líquida da empresa (`comissão − cashback`) e peso do cashback sobre a comissão
4. Métricas por comprador: ticket médio, cashback e receita líquida
5. Gráficos por grupo e evolução diária
6. Testes estatísticos: Kruskal-Wallis, ANOVA e Mann-Whitney par a par com correção de Bonferroni
7. Conclusão e recomendação

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise_cashback.ipynb
```

**Ferramentas:** Python, pandas, matplotlib, scipy
