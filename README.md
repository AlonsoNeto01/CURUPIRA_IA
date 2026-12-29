<p align="center">
  <img src="docs/assets/banner-curupira-ia.svg" alt="Curupira IA — Sala de Situação GovTech" width="100%" />
</p>

<p align="center">
  <a href="https://curupira-ia.pages.dev">
    <img src="https://img.shields.io/badge/PWA%20em%20Produção-curupira--ia.pages.dev-ea580c?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="PWA em Produção" />
  </a>
  <img src="https://img.shields.io/badge/Deep%20Learning-CurupiraNet%20v2%20(TensorFlow)-ff6f00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="CurupiraNet v2" />
  <img src="https://img.shields.io/badge/PostGIS%20%2B%20RLS-Supabase-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase PostGIS" />
  <img src="https://img.shields.io/badge/Satélites-NASA%20FIRMS%20VIIRS%20375m-0b3d91?style=for-the-badge&logo=nasa&logoColor=white" alt="NASA FIRMS" />
  <img src="https://img.shields.io/badge/Modo%20Floresta-100%25%20Offline--First-15803d?style=for-the-badge&logo=pwa&logoColor=white" alt="Modo Floresta Offline" />
</p>

<p align="center">
  <strong>Plataforma GovTech Multi-Tenant de Inteligência Artificial, Geoprocessamento Orbital e Despacho Tático Offline para Prevenção e Combate a Incêndios Florestais no Estado do Pará.</strong>
</p>

---

## 🧭 Sumário

1. [O que é o Curupira IA?](#-o-que-é-o-curupira-ia)
2. [Principais Recursos Operacionais](#-principais-recursos-operacionais)
3. [Arquitetura Completa do Ecossistema](#-arquitetura-completa-do-ecossistema)
4. [Municípios Monitorados (Multi-Tenant)](#-municípios-monitorados-multi-tenant)
5. [Motor de IA (CurupiraNet v2) e Risco Espacial Hexagonal 72h](#-motor-de-ia-curupiranet-v2-e-risco-espacial-hexagonal-72h)
6. [Modo Floresta (100% Offline-First)](#-modo-floresta-100-offline-first)
7. [Validação Científica (Expanding Window CV)](#-validação-científica-expanding-window-cv)
8. [Tour Visual & Galeria de Prints](#-tour-visual--galeria-de-prints)
9. [Estrutura do Repositório](#-estrutura-do-repositório)
10. [Guia Completo de Instalação e Deploy](#-guia-completo-de-instalação-e-deploy)
11. [Segurança, Multi-Tenancy e Governança (ICMS Verde)](#-segurança-multi-tenancy-e-governança-icms-verde)

---

## 🔥 O que é o Curupira IA?

O **Curupira IA** nasce para transformar a resposta a queimadas na Amazônia de **reativa** para **preventiva e orientada a dados**. Em vez de apenas listar pontos de calor após o incêndio se alastrar, a plataforma combina:

- **Monitoramento Orbital Contínuo (a cada 2h):** ingestão automática de focos de calor **VIIRS 375 m** da NASA FIRMS (`S-NPP`, `NOAA-20` e `NOAA-21`), recortados espacialmente no **PostGIS** pelos limites oficiais do IBGE e etiquetados automaticamente em sobreposição com **Terras Indígenas (TI)**, **Unidades de Conservação (UC)**, **Territórios Quilombolas**, **APPs** e **CAR**.
- **Previsão Temporal Multi-Horizonte 72h (`CurupiraNet v2`):** ensemble neural de 3 sementes com *Monte Carlo Dropout* (30 amostras estocásticas) e **Incerteza Conformal 95%**, prevendo o volume de focos em `D+1`, `D+2` e `D+3` e a probabilidade de **Dia Crítico (`≥ 5` focos)**.
- **Mapa Preditivo Hexagonal (Grade de 6 km):** 4.097 hexágonos calibrados com 8 anos de climatologia (2018–2025), interpolação IDW de vento e chuva previstos (Open-Meteo NWP) e física de propagação a favor do vento (*downwind*), apontando **onde** o fogo tem maior probabilidade de avançar nas próximas 72 horas.
- **App Tático PWA *Offline-First* (Modo Floresta):** funciona diretamente no navegador ou instalado no celular do brigadista **sem internet**, mantendo mapas em cache, clusterização **DBSCAN** no dispositivo, conversão de coordenadas para **GMS (rádio/Garmin)**, bússola azimutal por GPS, registro de ocorrências em campo (`CAMPO_BRIGADA`) com sincronização automática e emissão de **Boletim Oficial em PDF com Hash SHA-256** pronto para prestação de contas do **ICMS Verde (SEMAS-PA)**.

---

## ⚡ Principais Recursos Operacionais

| Módulo | O que entrega para Gestores (SEMMA / Defesa Civil) e Brigadistas |
| :--- | :--- |
| **🛰️ Monitoramento Real** | Faixa executiva de 4 KPIs (*Focos*, *Frentes DBSCAN*, *Área em ha*, *Potência Radiativa em MW*), janela temporal `24h / 48h / 7 dias` e filtro rápido (`Todas \| Críticas \| Altas`). |
| **🗺️ Mapas Híbridos sem Falha de Zoom** | **Satélite Híbrido** (Esri World Imagery com `maxzoom: 14` + *overzoom* suave até 17, eliminando `"Map data not yet available"`), rótulos de cidades/rios/estradas, alternância instantânea para **Mapa Urbano/Vias** ou **Escuro Tático**, pin interativo da **Sede Municipal**, escala métrica (km) e tela cheia. |
| **🧭 Geoprocessamento Tático Local** | Clusterização **DBSCAN** (`ε = 4,5 km`), união morfológica (`r = 1,8 km`), cálculo de área (ha) e FRP acumulado (MW) rodando 100% no celular com `@turf/turf`, além de coordenadas **GMS** e **azimute + distância** via GPS. |
| **🧠 IA de Previsão 72h + XAI** | Prognóstico `D+1`, `D+2` e `D+3`, curva contínua (**14 dias observados + 72h previstas**), explicabilidade física do dia (**VPD**, **Nesterov**, **Angström**, **Solo 0–7 cm**, ciclo antrópico de fim de semana) com interpretações em linguagem humana (*"Ar muito seco"*, *"Vegetação inflamável"*). |
| **⬡ Mapa Hexagonal de Zonas de Risco** | Rampa contínua de 5 níveis (`35 Moderado` → `58 Alto` → `78 Crítico` → `90 Severo` → `97+ Epicentro`) com desempate físico no topo e lista dos **Top 15 Setores para Patrulha**. |
| **📄 Boletim Oficial em PDF (SHA-256)** | Geração vetorial 100% offline no navegador contendo cabeçalho institucional, risco 24h, tabela 72h, diagnóstico biofísico, Top 10 frentes DBSCAN, Top 5 setores prioritários e **Hash SHA-256** de integridade documental. |
| **🌲 Modo Floresta (Offline)** | Sessão persistente offline (`curupira_perfil_cache`), banco local **IndexedDB (Dexie v3)** para municípios, focos, previsões, série 14d e zonas hexagonais, além da fila `outboxCampo` que envia ocorrências assim que o sinal voltar. |
| **📲 Alertas Automáticos (Telegram)** | Envio automático de boletim para a Defesa Civil / SEMMA sempre que um município atinge nível **ALTO** ou **CRÍTICO**, com registro de auditoria na tabela `alertas_log`. |

---

## 🏗️ Arquitetura Completa do Ecossistema

Toda a infraestrutura foi projetada para operar com **custo de servidor próximo de zero** (camadas gratuitas de Cloudflare, Supabase e GitHub Actions) sem abrir mão de rigor científico e isolamento multi-prefeitura.

```mermaid
flowchart LR
    subgraph FONTES["📡 Fontes de Dados Abertas"]
        NASA["NASA FIRMS NRT<br/>VIIRS S-NPP / NOAA-20 / NOAA-21"]
        OM["Open-Meteo API<br/>Clima 16d + Previsão NWP 72h"]
    end

    subgraph EDGE["☁️ Ingestão Contínua (Cloudflare)"]
        CFW["Cloudflare Worker<br/>Cron: a cada 2h UTC<br/>/health • POST /sync"]
    end

    subgraph DB["🗄️ Supabase (PostgreSQL + PostGIS + RLS)"]
        RPC["RPC inserir_focos_filtrados<br/>ST_Contains(polígono IBGE)"]
        T1[("focos_incendio<br/>+ Trigger TI/UC/CAR")]
        T2[("serie_diaria_municipio<br/>Nesterov & Dry Spell")]
        T3[("previsoes_ia<br/>72h + IC 95% + XAI")]
        T4[("grade_hexagonal_municipio<br/>4.097 hexágonos 6 km")]
        T5[("risco_espacial_72h<br/>Top 80 setores/dia")]
    end

    subgraph ML["🧠 Motor Diário IA (GitHub Actions • 09:17 UTC)"]
        PY1["predict_daily.py<br/>CurupiraNet v2 (3 seeds × 10 MC)"]
        PY2["spatial_risk.py<br/>IDW + Downwind + Reincidência"]
        TG["Bot Telegram<br/>Alertas ALTO / CRÍTICO"]
    end

    subgraph CLIENT["📱 App Tático PWA (Cloudflare Pages)"]
        PWA["React + MapLibre + Turf + jsPDF<br/>curupira-ia.pages.dev"]
        IDB[("IndexedDB (Dexie v3)<br/>Modo Floresta + outboxCampo")]
    end

    NASA -->|CSV 3 sensores| CFW
    CFW -->|JSON lote| RPC
    RPC --> T1
    OM -->|Retry/Backoff| PY1
    OM -->|IDW Lote/Fallback| PY2
    T1 -->|Paridade 1:1 VIIRS| PY1
    T1 -->|Focos ativos 48h| PY2
    T4 --> PY2
    PY1 --> T2
    PY1 --> T3
    PY1 --> PY2
    PY2 --> T5
    PY1 -->|Risco Alto/Crítico| TG
    T1 & T2 & T3 & T5 <-->|Auth + RLS + Realtime| PWA
    PWA <-->|Cache + Sync Auto| IDB
```

---

## 🗺️ Municípios Monitorados (Multi-Tenant)

A arquitetura suporta escalabilidade para os 144 municípios do Pará via cadastro em `municipios_ibge`. Atualmente, **5 municípios estratégicos** operam com grade hexagonal calibrada (2018–2025) e pin da sede urbana no PWA:

| Município (UF) | Código IBGE | Sede Urbana (Lon, Lat) | Status |
| :--- | :---: | :---: | :---: |
| **Oriximiná (PA)** | `1505304` | `-55.8661, -1.7656` | ✅ Ativo (Piloto + Validação 4 Folds) |
| **Óbidos (PA)** | `1505106` | `-55.5186, -1.9022` | ✅ Ativo |
| **Santarém (PA)** | `1506807` | `-54.7083, -2.4431` | ✅ Ativo |
| **Paragominas (PA)** | `1505502` | `-47.3522, -2.9956` | ✅ Ativo |
| **Altamira (PA)** | `1500602` | `-52.2064, -3.2033` | ✅ Ativo |

---

## 🧠 Motor de IA (CurupiraNet v2) e Risco Espacial Hexagonal 72h

### 1. Previsão Temporal (`ml-worker/predict_daily.py` + `ml-worker/features.py`)
- **Zero *Training-Serving Skew*:** a função `engenharia_biofisica()` reproduz exatamente as 22 variáveis causais do treinamento, incluindo a adaptação ponderada das camadas de umidade do solo do Open-Meteo Forecast (`0–1`, `1–3`, `3–9`, `9–27 cm`) para a profundidade ERA5-Land (`0–7 cm` e `7–28 cm`).
- **Equivalência Física de Sensor Único VIIRS 375 m:** a função `obter_focos_snpp_recentes()` prioriza `VIIRS_SNPP` e, em eventuais janelas de ausência NRT do Suomi-NPP, calcula automaticamente a **média diária entre `VIIRS_NOAA20` e `VIIRS_NOAA21`** (com paginação `.range()`), evitando dupla contagem (`~2×`) e preservando a escala exata do treino.
- **Incerteza Quantificada:** 3 modelos treinados (`seed0`, `seed1`, `seed2`) × 10 passagens estocásticas de *Monte Carlo Dropout* = **30 trajetórias**, calibradas por **Split Conformal Prediction (95%)**.
- **Blindagem contra Instabilidades:** *retry* com *backoff* exponencial (`5s → 10s`), `timeout=(15, 75)`, pausa gentil entre pontos, cron deslocado para `09:17 UTC` (evitando pico mundial da hora cheia no Open-Meteo) e isolamento por município (`try/except`).

### 2. Motor Espacial Hexagonal (`ml-worker/spatial_risk.py`)
Para cada hexágono de 6 km do município, o algoritmo combina quatro componentes físicos vetorizados em NumPy:
1. **Reincidência Sazonal (2018–2025):** peso `0,50` no mês corrente e `0,25` em cada mês adjacente (`±1 mês`).
2. **Contágio Ativo 48h + Vetor do Vento (*Downwind*):** ponderação logarítmica pela potência radiativa (`FRP`) com bônus direcional de até `+75%` a favor do rumo para onde o vento empurra a pluma.
3. **Microclima Local (IDW 72h):** interpolação espacial inversa da distância da chuva prevista, temperatura máxima e VPD.
4. **Modulação Neural + Desempate Suave:** compressão assintótica acima de `75` (`75 + 24,5·(1 - e^{-excesso/0,35})`) e `np.lexsort` determinístico, eliminando empates em `100` e separando nitidamente o epicentro (`90–99,5`) da periferia (`35–75`).

---

## 🌲 Modo Floresta (100% Offline-First)

Em áreas remotas da Amazônia (ramais, calha norte, terras indígenas e unidades de conservação), o brigadista frequentemente opera sem sinal 4G/satélite. O Curupira IA foi projetado para continuar 100% funcional nessas condições:

```mermaid
sequenceDiagram
    actor Brigadista
    participant PWA as Curupira PWA (Service Worker)
    participant LS as localStorage + IndexedDB (Dexie v3)
    participant SB as Supabase PostGIS

    Note over Brigadista,SB: 1. Preparação na Base (Com Internet)
    Brigadista->>PWA: Login institucional + abertura do município
    PWA->>SB: Baixa municípios, focos, série 14d, previsões e zonas 72h
    PWA->>LS: Grava curupira_perfil_cache + espelho Dexie + tiles de mapa

    Note over Brigadista,LS: 2. Operação em Campo (Sem Internet — Modo Floresta)
    Brigadista->>PWA: Abre/recarrega o app (F5) sem sinal
    PWA->>LS: Restaura sessão local e dados em cache instantaneamente
    PWA-->>Brigadista: Exibe mapa em cache, DBSCAN local, GMS, bússola GPS e PDF offline
    Brigadista->>PWA: Registra ocorrência CAMPO_BRIGADA
    PWA->>LS: Enfileira na tabela outboxCampo (badge "pendente")

    Note over Brigadista,SB: 3. Retorno do Sinal (Sincronização Automática)
    PWA->>SB: Evento "online" → envia fila outboxCampo para focos_incendio
    SB-->>PWA: Confirma gravação PostGIS + etiquetagem TI/UC/CAR
    PWA->>LS: Limpa fila outboxCampo e atualiza painel ao vivo
```

---

## 📊 Validação Científica (Expanding Window CV)

A arquitetura **CurupiraNet v2** foi auditada com validação temporal rigorosa sem vazamento (*Expanding Window Cross-Validation*) em 4 regimes climáticos distintos de Oriximiná-PA:

| Fold (Ano de Teste) | Regime Climático | MAE Naive | MAE CurupiraNet v2 | R² (72h) | F1 Dia Crítico | PICP 95% |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Fold 1 (2022)** | Pico Extremo (255 focos/dia) | `6,694` | **`4,923`** | `0,236` | `0,671` | `97,2%` |
| **Fold 2 (2023)** | Super El Niño | `8,970` | **`7,093`** | `0,419` | `0,880` | `96,7%` |
| **Fold 3 (2024)** | Seca Severa | `6,792` | **`5,738`** | `0,425` | `0,761` | `96,4%` |
| **Fold 4 (2025)** | Operacional | `4,717` | **`3,787`** | `0,472` | `0,715` | `96,5%` |

> **Modelo Global Pará (Produção — 5 municípios, 2025):** ganho médio de **`+22,22%`** sobre o baseline Naive (`MAE = 4,5130` | `R² = 0,3830` | `F1 = 0,7200` | `PICP 95% = 96,4%`).

---

## 📸 Tour Visual & Galeria de Prints

O PWA em produção está disponível em **[https://curupira-ia.pages.dev](https://curupira-ia.pages.dev)**.

<details>
<summary><strong>📌 Como adicionar seus prints reais da Sala de Situação nesta galeria (4 capturas recomendadas)</strong></summary>

Salve suas capturas de tela na pasta `docs/screenshots/` com os nomes abaixo e descomente os links no `README.md`:

| Arquivo sugerido | O que mostrar no print |
| :--- | :--- |
| `docs/screenshots/01_monitoramento_real.png` | Aba **Monitoramento Real** com os 4 KPIs executivos, mapa Satélite Híbrido, pin da Sede e frentes DBSCAN. |
| `docs/screenshots/02_ia_previsao_72h.png` | Aba **IA de Previsão 72h** com alerta de risco, cartões `D+1..D+3`, mapa hexagonal de 5 faixas e Top Setores. |
| `docs/screenshots/03_modo_floresta_offline.png` | Banner laranja **Modo Floresta** ativo sem internet + ocorrência `CAMPO_BRIGADA` enfileirada no IndexedDB. |
| `docs/screenshots/04_boletim_oficial_pdf.png` | Exemplo do **Boletim Oficial em PDF** emitido offline com tabelas 72h, setores GMS e Hash SHA-256. |

</details>

---

## 📁 Estrutura do Repositório

```text
curupira-ia/
├── .github/
│   └── workflows/
│       └── ia_diaria.yml              # Cron diário (09:17 UTC) + execução manual no GitHub Actions
├── cf-worker/                         # Ingestão NASA FIRMS (Cloudflare Worker, Cron a cada 2h)
│   ├── src/index.ts                   # Parser CSV VIIRS (SNPP/NOAA20/NOAA21) + RPC PostGIS + /health + /sync
│   ├── wrangler.toml                  # Configuração do Worker e Cron Trigger ("0 */2 * * *")
│   └── package.json
├── docs/
│   └── assets/
│       └── banner-curupira-ia.svg     # Banner vetorial da Sala de Situação
├── ml-worker/                         # Motor de Deep Learning + Risco Espacial Hexagonal (Python)
│   ├── models/                        # Ensemble treinado CurupiraNet v2 (3 seeds .keras + metadados .pkl)
│   ├── features.py                    # Engenharia biofísica causal (VPD, Nesterov, Angström, Solo ERA5)
│   ├── predict_daily.py               # Pipeline diário: Open-Meteo (retry) → IA 72h → Supabase → Telegram
│   ├── spatial_risk.py                # Motor hexagonal 6 km (IDW vento/chuva + downwind + desempate suave)
│   └── requirements.txt               # Dependências leves (tensorflow-cpu, pandas, scikit-learn, supabase)
├── pwa/                               # App Tático PWA Offline-First (React + Vite + TypeScript)
│   ├── src/
│   │   ├── components/
│   │   │   ├── MapaTatico.tsx         # Mapa DBSCAN, focos, basemap switcher, overzoom e pin da Sede
│   │   │   └── MapaRiscoIA.tsx        # Mapa hexagonal preditivo 72h com gradiente contínuo (5 faixas)
│   │   ├── lib/
│   │   │   ├── boletimPdf.ts          # Gerador vetorial de Boletim Oficial PDF + Hash SHA-256 offline
│   │   │   ├── db.ts                  # Banco IndexedDB offline (Dexie v3 + fila outboxCampo)
│   │   │   ├── geoprocessing.ts       # DBSCAN, buffer/union Turf v7, conversão GMS e bússola azimutal
│   │   │   ├── mapConfig.ts           # Fontes Esri (maxzoom 14), Carto Voyager/Dark e coordenadas de sedes
│   │   │   └── supabase.ts            # Cliente Supabase + tipagens TypeScript
│   │   ├── App.tsx                    # Sala de Situação GovTech, Login com cache offline e 2 abas
│   │   ├── main.tsx                   # Registro de Service Worker com auto-reload transparente
│   │   └── index.css                  # Design System escuro responsivo (Inter + JetBrains Mono)
│   ├── vite.config.ts                 # VitePWA (Workbox CacheFirst para tiles Esri/OSM/Carto)
│   └── package.json
└── supabase/                          # Migrações SQL + PostGIS + Políticas Multi-Tenant (RLS)
    ├── 01_schema_multitenant.sql      # Tabelas, trigger de jurisdição TI/UC/CAR, RBAC/RLS e Realtime
    ├── 02_rpc_ingestao_postgis.sql    # Função RPC inserir_focos_filtrados com ST_Contains
    └── 03_grade_risco_espacial.sql    # Tabelas grade_hexagonal_municipio e risco_espacial_72h + RLS
```

---

## 🚀 Guia Completo de Instalação e Deploy

### Pré-requisitos
- **Node.js 20+** e **npm**
- **Python 3.11+** (para rodar o `ml-worker` localmente)
- Conta gratuita no **Supabase**, **Cloudflare** (Workers + Pages), **GitHub** e chave gratuita da **NASA FIRMS** (`MAP_KEY`)

---

### Passo 1 — Banco de Dados PostGIS (Supabase)
No **SQL Editor** do seu projeto Supabase, execute os scripts na ordem:
1. [`supabase/01_schema_multitenant.sql`](supabase/01_schema_multitenant.sql)
2. [`supabase/02_rpc_ingestao_postgis.sql`](supabase/02_rpc_ingestao_postgis.sql)
3. [`supabase/03_grade_risco_espacial.sql`](supabase/03_grade_risco_espacial.sql)

Em seguida, crie seu usuário em **Authentication → Users** e vincule-o na tabela `perfis_usuario` com `role = 'super_admin'`.

---

### Passo 2 — Cloudflare Worker de Ingestão Orbital (`cf-worker/`)

```powershell
cd cf-worker
npm install
npx wrangler login

# Cadastre os 4 segredos criptografados na Cloudflare
npx wrangler secret put SUPABASE_URL
npx wrangler secret put SUPABASE_SERVICE_KEY
npx wrangler secret put NASA_FIRMS_KEY
npx wrangler secret put SYNC_TOKEN

# Publica o Worker com Cron ativo a cada 2 horas
npm run deploy
```

**Endpoints disponíveis no Worker:**
- `GET /health` — monitoramento de disponibilidade (`{"status":"ok"}`)
- `POST /sync?dias=5` (Header `Authorization: Bearer SEU_SYNC_TOKEN`) — disparo manual sob demanda (1 a 5 dias para NRT)

---

### Passo 3 — Motor Diário de IA & GitHub Actions (`ml-worker/`)

**Para agendamento automático na nuvem (06h17 Belém):**
No repositório do GitHub, acesse **Settings → Secrets and variables → Actions** e cadastre:
- `SUPABASE_URL` *(obrigatório)*
- `SUPABASE_SERVICE_KEY` *(obrigatório)*
- `TELEGRAM_BOT_TOKEN` *(opcional — alertas automáticos)*
- `TELEGRAM_CHAT_ID` *(opcional — grupo da Defesa Civil/SEMMA)*

Depois, vá em **Actions → Curupira IA — Inferência Diária 72h (Global Pará) → Run workflow** (`main`).

**Para testar localmente:**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r ml-worker/requirements.txt

# Defina SUPABASE_URL e SUPABASE_SERVICE_KEY no ambiente (ou via .env protegido no .gitignore)
python ml-worker/predict_daily.py
```

---

### Passo 4 — App Tático PWA (`pwa/`) e Cloudflare Pages

Crie o arquivo `pwa/.env.local` *(ignorado pelo Git; use apenas a chave `anon` pública)*:
```env
VITE_SUPABASE_URL=https://SEU_PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=SUA_CHAVE_ANON_PUBLICA
```

Execute localmente ou gere o build de produção:
```powershell
cd pwa
npm install
npm run dev      # Servidor local em http://localhost:5173
npm run build    # Validação TypeScript + Bundle PWA + Service Worker (dist/)
```

**Deploy contínuo no Cloudflare Pages:**
Conecte este repositório no painel do Cloudflare Pages com:
- **Root directory:** `pwa`
- **Build command:** `npm run build`
- **Build output directory:** `dist`
- **Environment variables:** `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`

---

## 🛡️ Segurança, Multi-Tenancy e Governança (ICMS Verde)

- **Isolamento Estrito via RLS (Row-Level Security):** gestores municipais, brigadistas e auditores enxergam **apenas** dados do seu próprio `codigo_ibge`. Apenas perfis `super_admin` alternam entre os municípios.
- **Privilégio Mínimo:** o PWA utiliza exclusivamente a chave pública `anon` autenticada via Supabase Auth; gravações orbitais e de IA utilizam `service_role` restrita ao backend (Cloudflare Worker e GitHub Actions Secrets).
- **Rastreabilidade Documental:** cada Boletim Oficial em PDF recebe um **Hash SHA-256** calculado sobre o município, data de referência, prognóstico 72h, nível de risco e número de frentes, servindo como evidência técnica auditável para **SEMMA**, **Defesa Civil**, **Ministério Público** e prestação de contas do **ICMS Verde (SEMAS-PA)**.

---

<p align="center">
  Desenvolvido para proteção da Floresta Amazônica e fortalecimento da Defesa Civil Municipal no Pará.<br/>
  <strong>Curupira IA</strong> — <em>Ciência de Dados, Sensoriamento Remoto e Operação em Campo.</em>
</p>
