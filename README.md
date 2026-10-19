# 👋 Rafael Domingues

Engenheiro de Software & Pesquisador — focado em **orquestração autônoma de LLMs locais**, engenharia de contexto e manufatura generativa. Construo sistemas que extraem o máximo de hardware modesto, sem depender de APIs externas nem comprometer soberania de dados.

---

## 🧊 Projeto em Destaque: [Iceberg](https://github.com/passosdomingues/ideias)

**Orquestrador autônomo orientado por TDD para desenvolvimento de software usando LLMs locais** (via Ollama) com escalonamento adaptativo, terminal rico estilo Claude Code e governança por oráculos determinísticos.

### O que o Iceberg faz

- **Transforma uma ideia em código testado** — da semente `.md` até implementação com testes verdes, 100% autônomo
- **Roda em CPU comum** — calibrado para i7-8565U com 16 GB de RAM, sem GPU dedicada
- **TDD rigoroso** — testes congelados por SHA-256, verificação de "vermelho legítimo", reflexão automática em falhas
- **Escada de modelos adaptativa** — roteia entre Qwen 2.5 Coder (1.5B → 7B) com base em histórico de sucesso
- **Multi-projeto** — derive subprojetos de sementes, cada um com ciclo de vida isolado

### 🧪 Laboratório de Benchmarks (Lab)

O Iceberg inclui um **laboratório completo** para avaliar LLMs locais no hardware real, com intervalos de confiança Bayesianos:

| Modelo | GB | tok/s | Acertos/min | P(melhor) |
|---|---|---|---|---|
| `qwen2.5-coder:1.5b` | 0.99 | 21.65 | 0.91 | **69.3%** |
| `qwen2.5-coder:7b` | 4.68 | 5.49 | 0.65 | 17.8% |
| `qwen2.5:3b-instruct` | 1.93 | 11.77 | 0.58 | 9.7% |
| `qwen2.5:7b-instruct` | 4.68 | 5.51 | 0.52 | 3.2% |

> **Decisão empírica**: no i7-8565U, o modelo de 1.5B vence por throughput — erra mais, mas responde 4× mais rápido, resultando em mais acertos por minuto.

**Curva empírica de degradação por contexto** — modelo preditivo `tok/s = 1 / (a + b × ctx)` com R² > 0.96 para todos os modelos. Banda efetiva de leitura na geração: ~29.8 GB/s.

### Suite de Avaliação (`lab/evals/`)

Framework de avaliação verificável por código com contratos tipados:
- **Code & SQL** — execução em sandbox com subprocess
- **Math** — aritmética multi-etapas gerada dinamicamente
- **IFEval** — checagem estruturada de instruções JSON
- **Vision** — teste determinístico com imagens sintéticas PIL
- **FSM** — autômato finito com decomposição Fibonacci

```bash
make lab-evals          # Executa suite completa
make go SEMENTE=minha_ideia  # Transforma ideia em código testado
make chat               # REPL interativo estilo Claude Code
```

---

## 🔬 Outros Projetos Ativos

### [Multiagentes](https://github.com/passosdomingues/ideias)
Orquestração multi-sensorial de agentes com hearing, sight, memory e speech. Pipeline `make hear` → transcrição → indexação cognitiva → consulta via CLI.

### [WebApp Showcase](https://github.com/passosdomingues/webappshowcase)
Portfólio de aplicações web com deploy automatizado.

### [Cache](https://github.com/passosdomingues/cache)
Material acadêmico de disciplinas: Estatística, Computação Gráfica (Blender, Game Engine) e Computação Paralela.

### [APSU Game](https://github.com/passosdomingues/apsu-game)
Jogo em Java com arquitetura MPI, containerizado com Docker.

---

## 📅 Linha Temporal de Foco

```mermaid
gantt
    title Foco de Desenvolvimento (2025–2026)
    dateFormat  YYYY-MM
    axisFormat  %b %Y

    section LLMs Locais & Orquestração
    Iceberg: Orquestrador TDD Autônomo              :active, 2026-06, 2026-10
    Lab de Benchmarks & Avaliação                    :active, 2026-10, 2026-10
    Multiagentes (hearing, sight, memory)            : 2026-04, 2026-10

    section Engenharia de Contexto
    Context Engine (Grafo Cognitivo Local)           : 2025-11, 2026-06
    Transcribe (Whisper offline)                     : 2025-12, 2026-04

    section Computação Gráfica & Física
    Simulação Spacetime C++                          : 2025-09, 2026-02
    G-Code & Integração RUIDA/CNC                    : 2025-11, 2026-05
```

---

## 🛠️ Stack Tecnológica

### Linguagens & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

### IA & Modelos
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Qwen](https://img.shields.io/badge/Qwen_2.5-7C3AED?style=for-the-badge)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)

### Infraestrutura
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka_(Redpanda)-E2231A?style=for-the-badge&logo=apachekafka&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_Mint-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=white)

---

## 🚀 Impacto & Resultados

- **Iceberg Lab**: Benchmark empírico Bayesiano de 5 LLMs locais com intervalos de confiança de 90%, curvas de degradação por contexto e teste de estresse de 10 minutos — tudo rodando em hardware doméstico
- **Orquestração Autônoma**: Pipeline seed-to-code com TDD, escalonamento adaptativo e 120 testes unitários do motor
- **30+ protótipos** em hub de base tecnológica universitário
- **4 startups** mentoreadas estrategicamente (1 internacionalizada)
- **Soberania de dados**: Zero dependência de APIs externas para operação principal

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=passosdomingues&show_icons=true&theme=tokyonight&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=passosdomingues&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

📬 **Contato**: [rafaelpassosdomingues@gmail.com](mailto:rafaelpassosdomingues@gmail.com) · [@passosdomingues](https://github.com/passosdomingues)
