# Memória e marcos · Planejador de ciclos · ARA 3795

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja ciclos em calendários de marcos a partir do seu período e duração do ciclo: ciclos completos, total com margem, dia do ano final e semanas (sem sincronização de calendário ao vivo).** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja ciclos em calendários de marcos a partir do seu período e duração do ciclo: ciclos completos, total com margem, dia do ano final e semanas (sem sincronização de calendário ao vivo). A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Período e ciclo são seus números: a ferramenta faz a conta, não sincroniza calendário.
- Dias de margem fazem parte do plano, não são falha dele; orce-os com honestidade.
- O dia do ano final aqui é contagem corrida; use a ferramenta de deslocamento para virar data real.
- Ritmo intenso multiplica o período; escolha a variante antes de confiar no total.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:37950> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Período (dias, seu número)** = `365.0`
- **Duração do ciclo (dias)** = `30.0`
- **Margem (dias)** = `3.0`
- **Dia do ano inicial (1-366)** = `15.0`

Saídas:

- **Ciclos completos no período**: `12.17`
- **Total com margem (dias)**: `368.0`
- **Dia do ano final (contagem)**: `383.0`
- **Semanas totais**: `52.57`

```console
$ ./bin/ara3795 demo
Memory & Milestones Cycle Planner
{"agent": "ara3795", "name": "Memory & Milestones Cycle Planner", "inputs": [365.0, 30.0, 3.0, 15.0], "result": [12.17, 368.0, 383.0, 52.57]}
$ ./bin/ara3795 calculate 365.0 30.0 3.0 15.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3795","port":37950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não relógio ao vivo: este agente não tem sincronização de calendário, banco de fusos nem dados ao vivo - cada período, ciclo, fuso e hora é um número que você digita, e a demo usa datas fixas (dia do ano inicial 15, hora 9) para resultados determinísticos offline. A conta de datas é contagem gregoriana proléptica no modelo declarado; feriados reais, horário de verão, calendários históricos e astronomia pedem fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
