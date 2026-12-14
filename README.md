<div align="center">

# 📡 VagaRadar

<img src="docs/vagaradar-banner.svg" alt="VagaRadar — Career Intelligence" width="640" />

**Organize a busca por emprego e descubra, com números, o que falta aprender para cada vaga.**

[![CI](https://github.com/HernandesWolf/VagaRadar_H1/actions/workflows/ci.yml/badge.svg)](https://github.com/HernandesWolf/VagaRadar_H1/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20(Docker)-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[Status](#status-do-projeto) · [O diferencial](#o-diferencial-análise-de-lacunas) · [Como rodar](#como-rodar) · [API](#api) · [Arquitetura](#arquitetura) · [Testes e CI](#testes-e-ci) · [Limitações e roadmap](#limitações-e-roadmap)

</div>

---

## Status do projeto

Projeto de portfólio e uso individual/local, em evolução. Não é um serviço público multiusuário: a versão atual **não tem autenticação nem isolamento entre usuários** (detalhes em [Limitações e roadmap](#limitações-e-roadmap)). Os dados do perfil `demo` são **fictícios** — empresas, pessoas e vagas inventadas para demonstração.

## O problema

Quem procura emprego acompanha dezenas de vagas ao mesmo tempo: prazos, etapas, entrevistas, contatos e retornos, espalhados entre e-mails, planilhas e abas do navegador. O VagaRadar centraliza esse acompanhamento em uma API REST com interface web leve e vai além de "guardar vagas": **compara os requisitos de cada vaga com as competências declaradas** e mostra onde você já é competitivo e o que estudar primeiro.

## O diferencial: análise de lacunas

Você declara o que sabe (com nível), cadastra a vaga com seus requisitos, e o motor responde:

- **Score de aderência** de 0 a 100, com veredito;
- **Requisitos faltando**, separando obrigatórios de desejáveis, e os que precisam de **mais nível**;
- **Ranking** de todas as vagas, da mais para a menos aderente;
- **Prioridades de estudo**: tecnologias que mais aparecem como obrigatórias nas vagas em que há lacuna.

O motor é **determinístico, sem IA**: mesmo input, mesmo resultado — fácil de auditar e testar. Uma camada de LLM pode ser acoplada depois, como sugestão revisável (ver roadmap).

### Como o score é calculado

| Situação do requisito | Crédito |
|---|---|
| Seu nível **≥** o exigido | 100% (`MET`) |
| Seu nível **<** o exigido | proporcional: `nívelSeu / nívelExigido` (`PARTIAL`) |
| Competência não declarada | 0% (`MISSING`) |

`score = Σ(peso × crédito) / Σ(pesos) × 100`, com **obrigatório pesando 3** e **desejável pesando 1**. Níveis: `BEGINNER (1) < INTERMEDIATE (2) < ADVANCED (3)`.

Para a comparação não falhar por grafia, um **catálogo de tecnologias com apelidos** normaliza os nomes: `Spring-Boot`, `springboot` e `Spring Boot` são a mesma coisa; `postgres` → PostgreSQL; `k8s` → Kubernetes; `js` → JavaScript.

### Extração de requisitos do texto da vaga

`POST /api/jobs/extract-requirements` recebe a descrição da vaga e devolve **sugestões** de requisitos com a frase de evidência, para revisão antes de salvar. As regras reconhecem seções como _"Diferenciais"_ (→ opcional), marcadores como _"é um plus"_ e níveis como _"noções"_, _"experiência"_ ou _"sólido conhecimento"_.

## Funcionalidades implementadas

| Área | O que existe hoje |
|---|---|
| **Oportunidades** | CRUD de vagas (empresa, cargo, localidade, modalidade `REMOTE`/`HYBRID`/`ONSITE`, faixa salarial, link, descrição, prazo) com requisitos obrigatórios/desejáveis e nível mínimo; atualizar a vaga sincroniza os requisitos por diferença |
| **Busca** | Filtros combinados: texto livre, tecnologia (várias, com AND), localidade, modalidade e salário mínimo; ordenação por whitelist e paginação |
| **Candidaturas** | Uma por vaga, com máquina de estados validada (transição inválida → HTTP 409 explicando o que é permitido) |
| **Processo seletivo** | Etapas, entrevistas e contatos por candidatura (CRUD via API) |
| **Alertas** | Calculados sob demanda: prazo sem candidatura, entrevista próxima, follow-up vencido, etapa atrasada e candidatura parada; ordenados por severidade (`CRITICAL`/`WARNING`/`INFO`) |
| **Estatísticas** | Funil (enviadas → respostas → entrevistas → propostas), taxas, distribuição por status/modalidade e tecnologias mais pedidas |
| **Análise de lacunas** | Score por vaga, ranking, prioridades de estudo e extração de requisitos do texto |
| **Interface web** | HTML/CSS/JavaScript puro servido pelo próprio Spring Boot (mesma origem, sem build de front): painel com indicadores/funil/alertas, vagas, candidaturas, análise de lacunas e competências; layout responsivo |

## Como rodar

### Opção 1 — Docker (API + PostgreSQL 16)

Requer Docker com Compose.

```bash
git clone https://github.com/HernandesWolf/VagaRadar_H1.git
cd VagaRadar_H1
docker compose up --build
```

A API sobe em `http://localhost:8080` (o Compose publica a porta apenas em `127.0.0.1`, já que a API atual não tem autenticação) com o perfil `postgres` e dados de demonstração.

### Opção 2 — Maven com H2 (sem instalar banco)

Requer **JDK 17+** e **Maven 3.9+**. O banco padrão é H2 em arquivo (`./data/`), com o esquema criado pelas migrações Flyway.

```bash
# Com dados de demonstração fictícios (banco separado)
mvn spring-boot:run -Dspring-boot.run.profiles=demo

# Ou banco vazio
mvn spring-boot:run
```

### Endpoints úteis

| O quê | Onde |
|---|---|
| Interface web | http://localhost:8080 |
| Swagger UI (OpenAPI) | http://localhost:8080/swagger-ui.html |
| Health check | http://localhost:8080/actuator/health |
| Ranking de aderência | http://localhost:8080/api/gap-analysis/ranking |
| Estatísticas | http://localhost:8080/api/stats |
| Alertas | http://localhost:8080/api/alerts |

Exemplos de chamadas estão em [`docs/api-examples.http`](docs/api-examples.http). No VS Code, o repositório traz `.vscode/launch.json` (configuração "VagaRadar (com dados de demonstração)").

### Variáveis de ambiente

Nomes reconhecidos pela aplicação/Compose (valores ficam fora do repositório; os padrões do código são apenas para desenvolvimento local):

| Variável | Uso |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Conexão PostgreSQL no perfil `postgres` |
| `SPRING_PROFILES_ACTIVE` | Perfil ativo (o Compose define `postgres`) |
| `VAGARADAR_DEMO_DATA` | Carga de dados de demonstração no Compose |

## API

Documentação interativa completa no Swagger UI (`/swagger-ui.html`). Resumo dos recursos:

| Recurso | Endpoints |
|---|---|
| **Competências** | `GET/POST /api/skills` · `PUT/DELETE /api/skills/{id}` |
| **Vagas** | `GET/POST /api/jobs` · `GET/PUT/DELETE /api/jobs/{id}` |
| **Análise de lacunas** | `GET /api/jobs/{id}/gap-analysis` · `GET /api/gap-analysis/ranking` · `GET /api/gap-analysis/study-priorities` |
| **Extração de requisitos** | `POST /api/jobs/extract-requirements` |
| **Candidaturas** | `GET/POST /api/applications` · `GET/PUT/DELETE /api/applications/{id}` · `POST /api/applications/{id}/status` |
| **Etapas / entrevistas / contatos** | `GET/POST /api/applications/{id}/stages` (idem `interviews`, `contacts`) · `PUT/DELETE …/{itemId}` |
| **Painel** | `GET /api/stats` · `GET /api/alerts` |

Erros seguem o formato `ProblemDetail` (RFC 7807): 400 para validação (com erro por campo), 404 para recurso inexistente e 409 para regra de negócio — por exemplo, uma transição de status não permitida.

## Arquitetura

```text
src/main/java/com/vagaradar
├── analysis/     Motor de lacunas, catálogo de tecnologias e extrator (Java puro, sem Spring)
├── domain/       Entidades JPA e enums (ApplicationStatus contém a máquina de estados)
├── repository/   Spring Data JPA + JobSpecifications (filtros dinâmicos)
├── service/      Casos de uso e regras de negócio (@Transactional)
├── web/          Controllers REST, DTOs (records) e tratamento global de erros
└── config/       Beans, OpenAPI e carga de dados de demonstração
```

Decisões que valem destacar:

- **Motor de análise em Java puro**: a regra central não depende do framework e é testável com JUnit simples, sem subir contexto Spring.
- **Flyway em vez de `ddl-auto`**: esquema versionado em SQL, o mesmo em H2 (modo PostgreSQL) e em PostgreSQL.
- **DTOs como `record`**: entidades JPA nunca vazam para a API.
- **`Clock` injetável**: regras que dependem de "hoje" (alertas, datas) ficam testáveis.
- **Alertas sob demanda**: sem agendador nem estado duplicado; o alerta sempre reflete os dados atuais.
- **`open-in-view: false`**: acesso ao banco só na camada de serviço.

### Stack

Java 17 · Spring Boot 3.3.5 (Web, Data JPA, Validation, Actuator) · Flyway · H2 (padrão/demo) e PostgreSQL 16 (perfil `postgres`/Docker) · springdoc-openapi 2.6.0 (Swagger UI) · HTML5/CSS3/JavaScript puro na interface · Docker multi-stage (runtime com usuário sem privilégios).

## Testes e CI

**37 testes automatizados** (contagem de métodos `@Test` no código):

| Nível | Qtde | Cobertura |
|---|:--:|---|
| Unitários (Java puro) | 21 | Score e pesos, créditos parciais, agregação de lacunas, apelidos do catálogo, extração de requisitos, máquina de estados |
| Integração (`MockMvc` + JPA + H2 + Flyway) | 13 | Validação (400), conflitos (409), filtros combinados, sincronização de requisitos, ciclo de vida da candidatura, exclusão em cascata, estatísticas e alertas |
| Cenário de demonstração | 3 | A carga fictícia produz as estatísticas, alertas e ranking esperados |

```bash
mvn test     # roda a suíte
mvn verify   # o mesmo comando do CI
```

O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) roda em push para `main` e em pull requests: valida a sintaxe do JavaScript da interface (`node --check`) e executa `mvn -B verify` com JDK 17, publicando o relatório do Surefire como artefato.

## Limitações e roadmap

**Limitações da versão atual**

- Sem autenticação/autorização e sem isolamento entre usuários: é uma instância individual. Não exponha diretamente à internet nem cadastre dados pessoais/sensíveis sem antes implementar controle de acesso.
- A interface cobre painel, vagas, candidaturas, lacunas e competências; o detalhamento completo de etapas/entrevistas/contatos está disponível via API.
- Sem importação automática de vagas, notificações ou integração com portais de emprego.

**Roadmap (ainda não implementado)**

- [ ] Autenticação (Spring Security + JWT) e suporte multiusuário
- [ ] Detalhamento completo de candidaturas na interface (etapas, entrevistas, contatos)
- [ ] Testes com Testcontainers (PostgreSQL real) no CI
- [ ] Camada de LLM opcional como sugestão revisável, reaproveitando a interface do extrator de requisitos
- [ ] Notificações de alertas por e-mail
- [ ] Importação de vagas por link

## Autor

**HernandesWolf** — [GitHub](https://github.com/HernandesWolf) · [LinkedIn](https://www.linkedin.com/in/ernandes-j-barboza-a455232b5/)

Projeto construído como estudo aplicado de backend Java/Spring Boot: regras de negócio testáveis, API documentada e decisões de arquitetura registradas neste README.

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
