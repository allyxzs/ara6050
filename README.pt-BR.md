# Curador de Segurança e Iluminação · ARA 6050

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6050/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6050/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Segurança e Iluminação logo">

**Organizador de rede de vizinhos atentos.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de rede de vizinhos atentos. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pelo bairro onde você realmente mora: suas ruas, preços, rotas e notas neste aparelho vencem qualquer lista genérica, e os dados de vizinhos e da casa ficam privados.
- Rota bem iluminada é conquista coletiva: anote os pontos escuros, peça o conserto e volte pelo caminho claro. Em emergência, ligue para os serviços de emergência.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60500> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (pontos de iluminação e rotas)** = `88.0`
- **Já classificados** = `22.0`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `10.0`

Saídas:

- **Falta classificar**: `66.0`
- **Necessário por semana**: `6.6`
- **Projeção de classificados**: `42.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara6050 demo
Safety & Lighting Curator
{"agent": "ara6050", "name": "Safety & Lighting Curator", "inputs": [88.0, 22.0, 2.0, 10.0], "result": [66.0, 6.6, 42.0, 25.0]}
$ ./bin/ara6050 calculate 88.0 22.0 2.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6050","port":60500}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Rota bem iluminada é conquista coletiva: anote os pontos escuros, peça o conserto e volte pelo caminho claro. Em emergência, ligue para os serviços de emergência.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
