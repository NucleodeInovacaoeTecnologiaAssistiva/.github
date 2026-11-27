# Grupo de Tecnologias Assistivas (GTA)

[![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow.svg)](#projetos-ativos)
[![Curso](https://img.shields.io/badge/Curso-Bacharelado_em_TI_IMD_UFRN-blue.svg)](#sobre-o-gta)

> Bem-vindo(a) à organização oficial do **Grupo de Tecnologias Assistivas (GTA)**. Desenvolvemos pesquisas e soluções tecnológicas acessíveis voltadas para a autonomia, mobilidade e inclusão de pessoas com deficiência.

---

## Sobre o GTA

O **Grupo de Tecnologias Assistivas (GTA)** é formado por professores e estudantes do **Bacharelado em Tecnologia da Informação (BTI)** do **Instituto Metrópole Digital (IMD/UFRN)**. Unimos o aprendizado acadêmico à engenharia de software, redes, algoritmos, hardware e design inclusivo para resolver desafios reais de acessibilidade.

*(Nota: o nome definitivo do grupo — mantendo o termo "assistiva" — e os nomes finais dos projetos estão em processo de votação interna, assim como a criação da nova identidade visual com mapa e símbolo de Wi-Fi.)*

## Objetivo Geral

Pesquisar, prototipar e validar soluções tecnológicas assistivas abertas e acessíveis para promover independência e inclusão social de pessoas com deficiência visual.

---

## Projetos Ativos

### 1. Accessway (Projeto 1 — Navegação Indoor)

- **Repositório:** [grupo-de-tecnologias-assistivas/accessway](https://github.com/grupo-de-tecnologias-assistivas/accessway)
- **Estudos e documentação:** [accessway/docs](https://github.com/grupo-de-tecnologias-assistivas/accessway/tree/main/docs)

Aplicativo móvel de orientação em ambientes fechados (**GPS Indoor**) para pessoas com cegueira ou baixa visão, onde o GPS tradicional por satélite não funciona:

- **Localização por Wi-Fi:** detecção de pontos de acesso (APs), auditoria de logs do andar, análise de sinal RSSI, validação com microcontrolador **ESP32** e estudo de viabilidade de terceiro ponto de acesso (simulação com NVIDIA Sionna).
- **Roteamento e Trilateração:** mapeamento digital em grafo e algoritmos de busca/trilateração para indicar onde a pessoa está e guiá-la até o destino.
- **Portabilidade e Acessibilidade:** migração do projeto para **Kotlin Multiplatform (KMP)**, interface assistiva por voz e suporte previsto a **fones de condução óssea**.

### 2. Leitura com a Própria Voz (Projeto 2 — Nome em definição)

- **Repositório:** [grupo-de-tecnologias-assistivas/leitura-propria-voz](https://github.com/grupo-de-tecnologias-assistivas/leitura-propria-voz)
- **Estudos e pesquisas:** [leitura-propria-voz/estudos](https://github.com/grupo-de-tecnologias-assistivas/leitura-propria-voz/tree/main/estudos)

Aplicativo para pessoas com deficiência visual lerem textos com a **própria voz**, a partir de modelos treinados/adaptados com essa voz (iniciando os primeiros experimentos com modelos pré-treinados):

- **Voice Clone (Clonagem de Voz):** criação do clone de voz e construção de verificação (check) de qualidade do resultado.
- **Text-to-Speech (TTS):** levantamento do estado atual de soluções e modelos mais simples para iniciar os testes.

### Estudos Gerais

- **Repositório histórico/base:** [grupo-de-tecnologias-assistivas/Estudos](https://github.com/grupo-de-tecnologias-assistivas/Estudos) — ambiente Conda inicial (`environment.yml`) e histórico de estudos do grupo. Os estudos específicos de cada projeto ficam nos respectivos repositórios públicos.

---

## Fluxo de Trabalho (Flow)

Para organizar o desenvolvimento e as pesquisas do grupo, adotamos um fluxo padronizado em todos os repositórios da organização. Consulte o guia completo e acessível em [CONTRIBUTING.md](https://github.com/grupo-de-tecnologias-assistivas/.github/blob/main/CONTRIBUTING.md).

### Sprints e Rituais

- **Sprints de 15 dias:** todo trabalho é planejado e acompanhado em ciclos quinzenais no quadro [GTA-Kanban](https://github.com/orgs/grupo-de-tecnologias-assistivas/projects/1).
- **Reunião de Sprint Review (a cada 15 dias):** ao final de cada sprint, o grupo apresenta o que foi produzido, valida resultados e define as prioridades da próxima sprint.
- **Journal Club:** espaço nas reuniões para compartilhar artigos, ferramentas e referências encontradas pelos membros. Todo material relevante deve ser compartilhado com o grupo e registrado na pasta de estudos pública do projeto correspondente.

### Branches

Adotamos o modelo **`main` + `develop` + `feature`**:

| Branch | Finalidade | Regra de atualização |
| --- | --- | --- |
| `main` | Versão estável e validada do projeto | Recebe apenas merges da `develop` via Pull Request aprovado |
| `develop` | Integração contínua das entregas da sprint | Recebe merges de branches `feature/...` via Pull Request aprovado |
| `feature/<descricao>` | Desenvolvimento de tarefa, estudo ou correção | Criada a partir da `develop` (ex.: `feature/12-migrar-kmp`) |

### Commits (Conventional Commits)

Todas as mensagens de commit devem seguir o padrão **Conventional Commits**:

- `feat:` nova funcionalidade (ex.: `feat: adicionar leitura de sinal RSSI no ESP32`)
- `fix:` correção de erro ou bug (ex.: `fix: corrigir filtro de BSSID no log`)
- `docs:` documentação, atas ou guias (ex.: `docs: atualizar fluxo de trabalho da org`)
- `research:` estudos, notebooks e experimentos (ex.: `research: avaliar modelos iniciais de voice clone`)
- `refactor:` refatoração sem alterar comportamento
- `test:` criação ou ajuste de testes
- `chore:` configurações, dependências e organização

### Pull Requests e Revisão

- Todo trabalho deve entrar por **Pull Request (PR)** vinculado à respectiva issue (ex.: `Closes #12`).
- Cada Pull Request exige **pelo menos 1 revisão aprovada** de outro membro do grupo antes do merge.

### Colunas do Quadro Kanban (`GTA-Kanban`)

1. **Fase de Estudos:** pesquisas em andamento, testes exploratórios e preparação de apresentações (quem está estudando um tema atribui a issue a si).
2. **Backlog:** demandas mapeadas e priorizadas para futuras sprints.
3. **Ready:** tarefas prontas e refinadas para entrar na sprint atual.
4. **In progress:** itens em execução ativa na sprint.
5. **In review:** Pull Requests abertos aguardando revisão de outro membro.
6. **Done:** tarefas revisadas, aprovadas e integradas.
