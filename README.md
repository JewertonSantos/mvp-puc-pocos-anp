# mvp-puc-pocos-anp
# MVP — Análise de Dados e Boas Práticas: Poços Terrestres (Norte e Nordeste)

Projeto acadêmico de análise exploratória e descritiva sobre a atuação de operadoras e a eficiência produtiva em **poços terrestres (`TERRA_MAR == "T"`)** nas regiões **Norte e Nordeste**, no período de **01/2026 a 09/2026**, com base em dados públicos da **ANP/BDEP**.

## 1. Objetivo e Hipóteses
* **H1 (Participação por status e operadora):** Avalia a distribuição percentual de poços (em produção/injeção e abandonados) entre operadoras nas regiões Norte e Nordeste.
* **H2 (Eficiência produtiva e volumétrica):** Avalia volumes produzidos (`m³` para óleo e `Mm³` para gás) e produtividade por poço (`m³/poço` e `Mm³/poço`), complementada pela análise de dispersão via mediana e quartis (`Q1`, `Q2`, `Q3` e `IQR`).

## 2. Metodologia e Boas Práticas (D1–D3)
* **Cruzamento de bases:** Integração pela chave `Poço`.
* **Preservação de `NaN` (D2):** Ausências não são convertidas arbitrariamente em zero sem critério.
* **Preservação de extremos (D3):** Valores extremos reais são mantidos para não mascarar poços de alta/baixa produtividade.
* **Dispersão por poço:** Uso de quartis, mediana e `IQR` (boxplot) para avaliar consistência de portfólio além das médias/razões agregadas.

## 3. Principais Resultados e Limitações
* **Conclusões:** As evidências das figuras e tabelas apoiam **H1** e **H2** no recorte analisado.
* **Limitações:** Recorte restrito a `01/2026–09/2026` (sem série histórica plurianual), necessidade de atenção às unidades (`m³` vs. `Mm³`), ausência de teste estatístico formal e dependência da ordem de execução das células (ex.: definição prévia de `prod_terra`).

## 4. Notebook e Execução
* **Notebook principal:** https://colab.research.google.com/drive/1OlLyTFG_-_uk3GSxLdyrv-zhjGYTVnPp
