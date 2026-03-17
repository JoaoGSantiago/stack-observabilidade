# Projeto Observabilidade

Projeto Next.js com observabilidade completa usando OpenTelemetry, Tempo, Prometheus, Loki e Grafana.

## Visao Geral

Este repositorio contem:

- Aplicacao web em Next.js 16
- Instrumentacao de traces via OpenTelemetry
- Coleta e roteamento de telemetria com OpenTelemetry Collector
- Armazenamento de traces no Tempo
- Armazenamento e consulta de metricas no Prometheus
- Coleta de logs com Promtail + Loki
- Dashboards prontos no Grafana
- Banco PostgreSQL para a aplicacao

## Arquitetura

Fluxo de observabilidade:

1. A aplicacao envia traces OTLP HTTP para o `otel-collector`.
2. O `otel-collector` exporta traces para o `tempo`.
3. O `tempo` gera metricas de span (span metrics) e faz remote write para o `prometheus`.
4. O `prometheus` tambem faz scrape de componentes de infra (node-exporter, cadvisor, etc).
5. O `grafana` consulta Prometheus/Tempo/Loki para os dashboards.

## Estrutura Principal

- `docker-compose.yaml`: app + postgres
- `docker-compose.observability.yaml`: stack de observabilidade
- `instrumentation.ts`: instrumentacao OTel da aplicacao
- `observability/otelcollector/otelcollector.yaml`: pipeline do collector
- `observability/tempo/tempo.yaml`: configuracao do Tempo e metrics generator
- `observability/prometheus/prometheus.yaml`: jobs de scrape e regras
- `observability/grafana/dashboards/dashboard-sistema40.json`: dashboard provisionado

## Pre-requisitos

- Docker e Docker Compose
- Node.js 20+
- pnpm

## Subindo o Ambiente

### 1) Subir app + banco

```bash
docker compose up -d --build
```

### 2) Subir observabilidade

```bash
docker compose -f docker-compose.observability.yaml up -d --build
```

### 3) URLs

- App: http://localhost:3000
- Grafana: http://localhost:3001
- Prometheus: http://localhost:9090

## Desenvolvimento Local (sem Docker da app)

```bash
pnpm install
pnpm dev
```

## Guia Visual do Dashboard

Esta secao organiza os paineis por assunto e explica rapidamente o que cada metrica significa.

Observacao: as imagens abaixo usam caminhos locais. Coloque os prints em `docs/images/` com os nomes sugeridos.

### 1) Visao Geral do Dashboard

Assunto: panorama rapido da saude da aplicacao e da infraestrutura.

![Visao geral do dashboard](docs/images/01-visao-geral.png)

### 2) Paginas Mais Lentas

Assunto: quais rotas (`http_target`) estao com maior latencia media no periodo.

Como ler:

- valor maior = pagina mais lenta
- unidade geralmente em `ms` ou `s`
- use para encontrar gargalos de endpoint

![Paginas mais lentas](docs/images/02-paginas-mais-lentas.png)

### 3) Quantidade de Spans Executados

Assunto: volume de spans por metodo/rota.

O que e span:

- span e uma unidade de trabalho em um trace (ex: uma requisicao GET, uma chamada interna, uma consulta)
- mais spans normalmente significa mais atividade/carga

![Quantidade de spans executados](docs/images/03-spans-executados.png)

### 4) TPS, Latencia Media e Taxa de Erros (RED)

Assunto: indicadores principais de confiabilidade.

Definicoes:

- TPS: throughput (requisicoes por segundo)
- Latencia media: tempo medio de resposta
- Taxa de erros: percentual de requisicoes com erro

![RED metrics](docs/images/04-red-metrics.png)

### 5) Latencia P95 / P99

Assunto: comportamento da cauda de latencia.

Definicoes:

- P95: 95% das requisicoes terminaram ate esse tempo
- P99: 99% das requisicoes terminaram ate esse tempo
- se P95/P99 sobe muito, poucos usuarios estao sofrendo lentidao severa

![Latencia P95 e P99](docs/images/05-p95-p99.png)

### 6) Heatmap de Latencia

Assunto: distribuicao da latencia ao longo do tempo.

Como ler:

- eixo vertical: faixas de latencia
- cor mais intensa: maior concentracao de eventos na faixa
- bom para identificar picos e mudancas de perfil de performance

![Heatmap de latencia](docs/images/06-heatmap-latencia.png)

### 7) Apdex

Assunto: indice de satisfacao do usuario com base em tempo alvo.

Como interpretar:

- proximo de 1.0 (ou 100%) = experiencia muito boa
- entre 0.85 e 0.94 = aceitavel, com atencao
- abaixo de 0.85 = precisa acao

Formula usada no projeto (T=300ms):

`Apdex = (Satisfeito + Toleravel/2) / Total`

![Apdex](docs/images/07-apdex.png)

### 8) CPU, Memoria e Rede dos Containers

Assunto: saude da infraestrutura durante picos de carga.

Como ler:

- CPU alta sustentada pode indicar gargalo de processamento
- memoria crescendo sem cair pode indicar vazamento
- rede com picos ajuda a correlacionar com eventos de trafego

![Infraestrutura](docs/images/08-infra-cpu-mem-rede.png)
### 9) Node.js

Assunto: comportamento de runtime da aplicacao.

Exemplos de uso:

- acompanhar `RSS/Working Set` do Node.js
- correlacionar latencia da app com recursos do banco

![Node e PostgreSQL](docs/images/09-node-postgres.png)

### 10) Service Graph

Assunto: relacao entre servicos, volume de chamadas, latencia e erros.

Para que serve:

- visualizar dependencias
- identificar quem chama quem
- localizar ponto de falha mais provavel

![Service graph](docs/images/10-service-graph.png)

### 11) Traces Recentes

Assunto: ultimas execucoes para investigacao detalhada.

Para que serve:

- abrir trace especifico
- inspecionar duracao de cada span
- encontrar etapa lenta dentro da requisicao

![Traces recentes](docs/images/11-traces-recentes.png)

### 12) Logs de Erro e Logs Gerais

Assunto: evidencia textual para diagnostico (stacktrace, mensagem, contexto).

Boas praticas:

- correlacionar erro com trace e timestamp
- validar se erro impactou taxa de erro e latencia

![Logs](docs/images/12-logs.png)


