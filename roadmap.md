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

## Status — checkpoint (Fases 0–5 concluídas)

**Concluído:**
- Fase 0–1: setup, dados, EDA
- Fase 2–4: modelo Poisson + Dixon-Coles, simulação de Monte Carlo (20k) com chaveamento oficial (Anexo C validado)
- Fase 5: backtest, calibração de hiperparâmetros (grade), recalibração (afiação) validada, recorte por confederação
- Predição jogo a jogo (grupos + mata-mata) e visualizações (probabilidades, tabelas de grupo, chaveamento)

**Parâmetros calibrados (Fase 5):** meia-vida = 3.0 anos · peso amistoso = 1.0 · alpha = 1e-3 · afiação s = 1.61

**Resultados-chave:** Argentina ~19% campeã, Brasil ~13%, Espanha ~12%. Acurácia backtest ~61%, log-loss 0.835 (vs baseline 1.05), ECE 2.8pp.

**Limitações medidas:** viés intercontinental (log-loss 0.96 entre confederações vs 0.79 intra); sem dados de elenco; sobredispersão dos gols.

**Falta fazer (Fase 6):**
- Consolidar funções em `src/` (data.py, model.py, simulation.py)
- README do projeto
- (Opcional/futuro) termo de confederação; dado externo de elenco (Transfermarkt) — testar no backtest antes de incorporar
