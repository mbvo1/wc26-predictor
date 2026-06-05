# Previsor da Copa do Mundo 2026

Modelo probabilístico para a Copa do Mundo FIFA 2026 (EUA / Canadá / México, formato de 48 seleções).
O projeto estima a probabilidade de cada jogo e simula o torneio inteiro para gerar as chances
de cada seleção avançar de fase, chegar à final e ser campeã.

## Abordagem

- **Modelo de gols de Poisson** no estilo Dixon-Coles, com **ponderação por decaimento temporal**
  (jogos mais recentes pesam mais — o ciclo 2022–2026 domina as estimativas sem descartar o histórico).
- **Simulação de Monte Carlo** do torneio: a fase de grupos usa os 72 confrontos já conhecidos;
  o mata-mata é montado dinamicamente a cada simulação, com desempate por saldo/gols e disputa de pênaltis.
- **Validação** em jogos passados (log-loss, Brier score) antes de confiar nos números.

## Estrutura

```
wc2026/
├── data/
│   └── raw/              # CSVs do dataset (não versionados)
├── notebooks/            # EDA e apresentação de resultados
├── src/                  # código do modelo, probabilidades e simulação
│   ├── data.py
│   ├── model.py
│   ├── probabilities.py
│   └── simulation.py
├── README.md
├── roadmap.md            # checklist de fases do projeto
├── requirements.txt
└── .gitignore
```

## Dados

Dataset "International football results from 1872 to 2026", mantido por Mart Jürisoo.
- Kaggle: kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017
- GitHub (espelho): github.com/martj42/international_results

Arquivos usados: `results.csv` (núcleo) e `shootouts.csv` (calibrar pênaltis no mata-mata).
> Verifique a licença de uso no Kaggle/GitHub antes de redistribuir os dados.

## Ressalvas

Os resultados são **probabilidades, não certezas**. Futebol é um esporte de alta variância
e o modelo errará uma parcela dos jogos. O modelo é de nível de seleção: não enxerga lesões,
suspensões, convocações nem forma individual de jogadores. O formato de 48 seleções é inédito,
então a parte de mata-mata não tem precedente histórico para validação direta.
