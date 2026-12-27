# Guia de Segurança na Água · ARA 5663

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5663/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5663/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Segurança na Água logo">

**Guia interativo de segurança na água com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de segurança na água com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo seguro, não o manual inteiro: quem chega aprende ensaiando uma rotina bem feita, com o guia aberto e o número local de emergência visível.
- Segurança na água começa antes de alguém se molhar: um vigia nomeado, barreiras que fecham sozinhas e aula de natação tratada como habilidade de vida, não extra.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56630> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (lições de segurança na água)** = `16.0`
- **Temas já cobertos** = `4.0`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `8.0`

Saídas:

- **Temas restantes**: `12.0`
- **Necessário por semana**: `1.5`
- **Projeção de cobertos**: `12.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5663 demo
Water Safety Guide
{"agent": "ara5663", "name": "Water Safety Guide", "inputs": [16.0, 4.0, 1.0, 8.0], "result": [12.0, 1.5, 12.0, 25.0]}
$ ./bin/ara5663 calculate 16.0 4.0 1.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5663","port":56630}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança na água começa antes de alguém se molhar: um vigia nomeado, barreiras que fecham sozinhas e aula de natação tratada como habilidade de vida, não extra.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
