# Kvaesitso-Tech-feed
### Arquitetura — Kvaesitso Tech Feed

A arquitetura deve priorizar três requisitos: baixo consumo de RAM e bateria, coleta eficiente de notícias e integração com o Kvaesitso 1.41.0 sem modificar o launcher.

Minha recomendação é desenvolver o Tech Feed como um aplicativo Android independente, com um widget nativo e um mecanismo modular de agregação de conteúdo.

Decisão arquitetural: processamento local, sem servidor próprio, sem API paga e sem depender de inteligência artificial remota.

O sistema deve conseguir funcionar em aparelhos modestos, mesmo com conectividade intermitente.

### 1\. Visão geral

```mermaid

flowchart TB
    subgraph SOURCES["Camada de fontes"]
        RSS[RSS / Atom]
        API[APIs públicas]
        GH[GitHub Releases]
        HN[Hacker News]
    end

    subgraph INGESTION["Ingestão"]
        FETCH[Fetch Engine]
        PARSE[Parser]
        NORMALIZE[Normalizador]
    end

    subgraph INTELLIGENCE["Processamento"]
        FILTER[Filtros técnicos]
        CLASS[Classificador]
        DEDUP[Deduplicação]
        RANK[Ranking]
    end

    subgraph STORAGE["Persistência"]
        ROOM[(Room Database)]
        CACHE[Cache de imagens]
    end

    subgraph PRESENTATION["Interface"]
        REPO[News Repository]
        PROVIDER[Widget Provider]
        UI[Widget de notícias]
        APP[Aplicativo de configuração]
    end

    RSS --> FETCH
    API --> FETCH
    GH --> FETCH
    HN --> FETCH
    FETCH --> PARSE
    PARSE --> NORMALIZE
    NORMALIZE --> FILTER
    FILTER --> CLASS
    CLASS --> DEDUP
    DEDUP --> RANK
    RANK --> ROOM
    RANK --> CACHE
    ROOM --> REPO
    CACHE --> REPO
    REPO --> PROVIDER
    PROVIDER --> UI
    REPO --> APP
```

A separação é importante: o widget nunca deve fazer requisições de rede diretamente. Ele apenas consulta os dados já processados e armazenados.

### 2\. Estrutura de diretórios

Usaria uma arquitetura modular, mas evitaria dividir o projeto em dezenas de módulos Gradle. Para esse escopo, um único módulo Android com pacotes bem definidos é mais econômico de manter.

```text
KvaesitsoTechFeed/
│
├── app/
│   ├── src/main/
│   │   ├── java/dev/techfeed/
│   │   │
│   │   ├── core/
│   │   │   ├── network/
│   │   │   │   ├── HttpClient.kt
│   │   │   │   ├── NetworkMonitor.kt
│   │   │   │   └── RequestPolicy.kt
│   │   │   │
│   │   │   ├── database/
│   │   │   │   ├── NewsDatabase.kt
│   │   │   │   ├── NewsDao.kt
│   │   │   │   └── SourceDao.kt
│   │   │   │
│   │   │   └── common/
│   │   │       ├── Result.kt
│   │   │       └── Clock.kt
│   │   │
│   │   ├── data/
│   │   │   ├── model/
│   │   │   │   ├── NewsArticle.kt
│   │   │   │   ├── NewsSource.kt
│   │   │   │   └── Topic.kt
│   │   │   │
│   │   │   ├── parser/
│   │   │   │   ├── RssParser.kt
│   │   │   │   ├── AtomParser.kt
│   │   │   │   └── HtmlMetadataParser.kt
│   │   │   │
│   │   │   ├── repository/
│   │   │   │   └── NewsRepository.kt
│   │   │   │
│   │   │   └── sources/
│   │   │       ├── RssSource.kt
│   │   │       ├── HackerNewsSource.kt
│   │   │       └── GitHubSource.kt
│   │   │
│   │   ├── engine/
│   │   │   ├── IngestionEngine.kt
│   │   │   ├── ClassificationEngine.kt
│   │   │   ├── DeduplicationEngine.kt
│   │   │   ├── RankingEngine.kt
│   │   │   └── TopicEngine.kt
│   │   │
│   │   ├── worker/
│   │   │   ├── NewsSyncWorker.kt
│   │   │   └── CleanupWorker.kt
│   │   │
│   │   ├── widget/
│   │   │   ├── NewsWidgetProvider.kt
│   │   │   ├── NewsRemoteViewsService.kt
│   │   │   ├── NewsRemoteViewsFactory.kt
│   │   │   └── WidgetPreferences.kt
│   │   │
│   │   └── settings/
│   │       ├── SettingsActivity.kt
│   │       └── SourceSettings.kt
│   │
│   └── src/main/res/
│       ├── layout/
│       ├── drawable/
│       ├── xml/
│       └── values/
│
├── sources/
│   └── default-sources.json
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SOURCES.md
│   └── DATABASE.md
│
├── gradle/
├── build.gradle.kts
└── settings.gradle.kts
```

### Por que essa estrutura?

* `core`: infraestrutura compartilhada.

* `data`: coleta, parsing e persistência.

* `engine`: inteligência e processamento das notícias.

* `worker`: execução em segundo plano.

* `widget`: apresentação e integração Android.

* `settings`: configuração do usuário.

Isso mantém o processamento independente da interface e facilita substituir componentes futuramente.

### 3\. Modelo de dados

A estrutura principal será baseada em três entidades.

NewsArticle

```kotlin
data class NewsArticle(
    val id: String,
    val sourceId: String,
    val title: String,
    val summary: String?,
    val url: String,
    val imageUrl: String?,
    val publishedAt: Long,
    val category: String,
    val relevanceScore: Float,
    val clusterId: String?,
    val language: String
)
```

NewsSource

```kotlin
data class NewsSource(
    val id: String,
    val name: String,
    val feedUrl: String,
    val sourceType: String,
    val enabled: Boolean,
    val reliability: Float,
    val lastFetchedAt: Long?,
    val etag: String?,
    val lastModified: String?
)
```

Topic

```kotlin
data class Topic(
    val id: String,
    val name: String,
    val category: String,
    val keywords: List<String>,
    val priority: Float
)
```

No Room, `Topic` teria uma tabela própria para palavras-chave, em vez de depender de serialização de listas.

Também armazenaria identificadores canônicos e hashes para impedir notícias duplicadas.

### 4\. Motor de coleta

O `IngestionEngine` será responsável por coordenar todas as fontes.

Fluxo:

* Verificar conectividade.

* Consultar fontes habilitadas.

* Fazer requisições HTTP condicionais.

* Interpretar RSS, Atom ou APIs.

* Normalizar os metadados.

* Validar URLs e datas.

* Inserir ou atualizar os artigos no banco.

Uma otimização importante é usar `ETag` e `Last-Modified`.

Se uma fonte não tiver conteúdo novo, o servidor poderá responder com HTTP 304, evitando baixar novamente o feed inteiro.

Política de atualização:

| Operação                      | Intervalo                   |
| ----------------------------- | --------------------------- |
| Atualização normal            | 30 minutos                  |
| Atualização manual            | Imediata                    |
| Reprocessamento de relevância | Quando houver novos artigos |
| Limpeza do banco              | 24 horas                    |
| Remoção de notícias antigas   | 7–14 dias                   |

O WorkManager será responsável pela sincronização periódica, respeitando as restrições de bateria e conectividade do Android. O intervalo mínimo periódico do WorkManager é de 15 minutos.

### 5\. Sistema de classificação tecnológica

Essa será uma das partes mais importantes do projeto.

Não recomendo utilizar um LLM para classificar todas as notícias. Isso aumentaria consumo, latência e complexidade sem necessidade.

Usaria três etapas.

Etapa 1 — Classificação por palavras-chave

Exemplo de dicionário:

```text
HARDWARE:
CPU, GPU, AMD, Intel, NVIDIA, ARM,
RAM, DDR5, SSD, PCIe, motherboard

SOFTWARE:
Linux, Windows, Android, kernel,
drivers, firmware, software, APIs

AI:
LLM, GPT, inference, machine learning,
transformers, quantization, CUDA

OPEN_SOURCE:
GitHub, GitLab, FOSS, repository,
open source, release, pull request

SECURITY:
CVE, vulnerability, exploit, patch,
security update, zero-day
```

Etapa 2 — Classificação contextual

Uma notícia sobre NVIDIA pode tratar de mercado financeiro, não necessariamente de hardware.

Portanto, o classificador deve considerar título, resumo e contexto, não apenas palavras isoladas.

Podemos começar com TF-IDF e regras ponderadas, evoluindo posteriormente para embeddings locais.

Etapa 3 — Ranking

Minha proposta inicial:

Score = 0.30T + 0.25R + 0.20F + 0.15N + 0.10P

Onde:

* T = relevância técnica.

* R = relevância editorial.

* F = atualidade.

* N = confirmação por fontes independentes.

* P = preferência do usuário.

A pontuação de fontes deve considerar independência editorial: cinco portais reproduzindo a mesma agência não equivalem a cinco confirmações independentes.

### 6\. Widget Android

Aqui existe uma decisão técnica importante.

Para garantir rolagem vertical em diferentes launchers, recomendo utilizar `RemoteViews` com `ListView`, `RemoteViewsService` e `RemoteViewsFactory`.

Isso evita depender de comportamentos específicos de componentes Compose em widgets.

O widget terá três dimensões configuráveis:

* Pequeno: manchete principal e duas notícias.

* Médio: manchete e aproximadamente cinco notícias.

* Grande: feed com mais notícias e rolagem.

A interface deverá apresentar:

```text
TECH FEED                         ⟳

HARDWARE

NVIDIA apresenta novidades
para sua arquitetura de GPUs

Phoronix · 12 min

────────────────────────────

LINUX

Novo kernel recebe melhorias
de desempenho e estabilidade

Adrenaline · 28 min

────────────────────────────

INTELIGÊNCIA ARTIFICIAL

Novo modelo open source
apresenta avanços em inferência

Hacker News · 41 min

────────────────────────────

SOFTWARE

Atualização importante
para ferramenta de desenvolvimento

GitHub · 55 min
```

Sem imagens obrigatórias, sem animações desnecessárias e sem carregamento de rede durante a renderização.

### 7\. Otimização de recursos

As seguintes decisões serão requisitos de implementação:

| Recurso       | Estratégia                                  |
| ------------- | ------------------------------------------- |
| CPU           | Processamento somente quando necessário     |
| RAM           | Parsing incremental e consultas limitadas   |
| Rede          | ETag, HTTP cache e compressão               |
| Armazenamento | SQLite/Room com retenção limitada           |
| Bateria       | WorkManager e backoff                       |
| Imagens       | Carregamento opcional e cache limitado      |
| Interface     | Atualização somente quando os dados mudarem |

Outras otimizações:

* Requisições concorrentes limitadas a 3 fontes.

* Timeout de conexão e leitura.

* Retry exponencial para falhas.

* Índices no banco para data, categoria e relevância.

* Nenhuma dependência de servidor remoto próprio.

* Nenhuma coleta contínua em segundo plano.

### 8\. Segurança e confiabilidade

Cada fonte terá um nível de confiança configurável.

Também precisamos:

* Validar URLs antes de abri-las.

* Não executar HTML ou JavaScript recebido.

* Limitar tamanho dos feeds.

* Tratar XML com proteção contra XXE.

* Evitar duplicação por URLs canônicas e similaridade de títulos.

* Identificar claramente notícias de opinião, anúncios e conteúdo patrocinado.

Uma fonte comunitária poderá sugerir assuntos, mas não será tratada automaticamente como fonte jornalística.

### 9\. Roadmap de desenvolvimento

Eu dividiria o projeto em cinco fases:

| Fase | Entrega                                |
| ---- | -------------------------------------- |
| 0    | Estrutura, especificação e arquitetura |
| 1    | Coletor RSS/Atom e banco Room          |
| 2    | Classificação, agrupamento e ranking   |
| 3    | Widget rolável e integração Kvaesitso  |
| 4    | Configurações, otimizações e APK final |

### Stack definitiva

| Componente                | Tecnologia                 |
| ------------------------- | -------------------------- |
| Linguagem                 | Kotlin                     |
| Interface de configuração | Jetpack Compose            |
| Widget                    | Android RemoteViews        |
| Banco                     | Room / SQLite              |
| Rede                      | OkHttp                     |
| Parsing RSS               | Rome ou parser XML próprio |
| Agendamento               | WorkManager                |
| Preferências              | DataStore                  |
| Testes                    | JUnit + MockWebServer      |

### 10\. Decisões finais de arquitetura

Minha recomendação é manter o projeto independente, sem backend e sem IA obrigatória.

Existem três recursos que eu acrescentaria ao escopo inicial:

* Tech Radar: seção que prioriza acontecimentos técnicos importantes.

* Trending: identifica assuntos que estão ganhando atenção em várias fontes.

* Personalização: permite priorizar Linux, hardware, programação, IA ou outras categorias.

O resultado será um agregador que funciona como uma pequena central de inteligência tecnológica na tela inicial.

Próximo passo recomendado: fechar a especificação técnica da Fase 0 e depois implementar o coletor RSS/Atom com testes automatizados, antes de desenvolver o widget. Isso reduz o risco de construir uma interface bonita sobre uma infraestrutura de notícias instável.
