# Roteiro do projeto

Checklist das fases. Marcar `[x]` conforme concluir.

## Fase 0 — Setup
- [ ] Criar repositório no GitHub
- [ ] Estrutura de pastas (`data/`, `notebooks/`, `src/`)
- [ ] Ambiente Python 3.12 + `requirements.txt`
- [ ] Baixar `results.csv` e `shootouts.csv` para `data/raw/`
- [ ] Primeiro commit

## Fase 1 — Dados e EDA
- [ ] Carregar `results.csv` e casar nomes com `former_names.csv`
- [ ] Filtrar e preparar a base (datas, campo neutro, seleções da Copa)
- [ ] EDA: jogos por seleção no ciclo, distribuição de gols, efeito de mando de campo
- [ ] Notebook de EDA documentado

## Fase 2 — Modelo de força (Poisson + decaimento)
- [ ] Implementar a verossimilhança ponderada no tempo (peso = exp(-ξ·Δt))
- [ ] Estimar força de ataque/defesa de cada seleção
- [ ] Incluir fator de mando (zerado em campo neutro)
- [ ] Salvar/serializar os parâmetros do modelo

## Fase 3 — Probabilidades de jogo
- [ ] Função: (seleção A, seleção B) → distribuição de placares
- [ ] Derivar P(vitória)/P(empate)/P(derrota)
- [ ] Aplicar correção de Dixon-Coles para placares baixos
- [ ] Conferir contra resultados conhecidos (sanidade)

## Fase 4 — Simulação de Monte Carlo
- [ ] Simular a fase de grupos (72 jogos) com desempate por saldo/gols
- [ ] Montar o chaveamento do mata-mata dinamicamente
- [ ] Modelar disputa de pênaltis no mata-mata
- [ ] Rodar N simulações e agregar (avançar / final / campeão)

## Fase 5 — Validação e calibração
- [ ] Backtest em jogos/Copas passadas (log-loss, Brier score)
- [ ] Calibrar o parâmetro de decaimento ξ por validação
- [ ] Documentar limitações observadas

## Fase 6 — Comunicação
- [ ] Visualizações das probabilidades por seleção
- [ ] Tabela final de chances
- [ ] (Opcional) dashboard simples
