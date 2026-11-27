# Guia de Contribuição e Fluxo de Trabalho (GTA)

Este documento define o fluxo de trabalho padrão para todos os repositórios da organização **Grupo de Tecnologias Assistivas (GTA)**. Ele foi estruturado para ser claro, previsível e acessível para leitores de tela.

## 1. Estrutura dos Repositórios

| Repositório | Finalidade |
| --- | --- |
| [accessway](https://github.com/grupo-de-tecnologias-assistivas/accessway) | Projeto 1: código, testes e estudos específicos (`docs/`) do app de navegação indoor. |
| [leitura-propria-voz](https://github.com/grupo-de-tecnologias-assistivas/leitura-propria-voz) | Projeto 2: código, experimentos e estudos específicos (`estudos/`) do app de leitura com a própria voz. |
| [Estudos](https://github.com/grupo-de-tecnologias-assistivas/Estudos) | Ambiente base (`environment.yml`) e histórico inicial de estudos compartilhados do grupo. |
| [.github](https://github.com/grupo-de-tecnologias-assistivas/.github) | Governança da organização, página inicial, este guia e templates de issues e PRs. |

## 2. Sprints de 15 dias e Rituais

- **Duração da sprint:** 15 dias corridos.
- **Sprint Review e Planejamento:** a reunião do grupo acontece ao fim de cada sprint (a cada 15 dias) para revisar o que foi entregue, validar experimentos e planejar a sprint seguinte.
- **Journal Club:** qualquer membro que encontrar material útil (artigo, biblioteca, exemplo, ferramenta) pode compartilhá-lo com o grupo e apresentá-lo na reunião. Todo material de estudo deve ser salvo na pasta pública do projeto correspondente.
- **Quadro Kanban:** todas as demandas e estudos devem estar vinculados ao quadro [GTA-Kanban](https://github.com/orgs/grupo-de-tecnologias-assistivas/projects/1).

## 3. Fluxo de Branches (`main` + `develop` + `feature`)

Nunca faça commits diretamente na `main` ou na `develop`. Todo trabalho parte de uma branch `feature/...` criada a partir da `develop`:

1. Atualize sua branch `develop` local:

```bash
git checkout develop
git pull origin develop
```

2. Crie sua branch de trabalho a partir da `develop`, preferencialmente incluindo o número da issue:

```bash
git checkout -b feature/12-nome-curto-da-tarefa
```

3. Faça commits pequenos e claros seguindo o padrão **Conventional Commits** (veja a seção 4).
4. Envie a branch para o GitHub:

```bash
git push -u origin feature/12-nome-curto-da-tarefa
```

5. Abra um **Pull Request** da sua `feature/...` tendo como destino a branch **`develop`**.
6. Ao final da sprint (ou quando o conjunto de entregas da `develop` estiver validado), abra um Pull Request da **`develop` para a `main`**.

## 4. Padrão de Commits (Conventional Commits)

Formato obrigatório:

```text
<tipo>: <descrição curta no imperativo>
```

Ou, opcionalmente com escopo:

```text
<tipo>(<escopo>): <descrição curta no imperativo>
```

| Tipo | Quando usar | Exemplo |
| --- | --- | --- |
| `feat` | Nova funcionalidade de código | `feat(kmp): criar módulo compartilhado de cálculo RSSI` |
| `fix` | Correção de bug ou falha | `fix(wifi): filtrar entradas duplicadas de BSSID` |
| `docs` | Documentação, guias, READMEs e atas | `docs(accessway): validar roteiro de estudos para KMP` |
| `research` | Estudos, notebooks e experimentos | `research(tts): testar modelo pré-treinado de voice clone` |
| `refactor` | Reestruturação de código sem mudar comportamento | `refactor(grafo): extrair função de cálculo de distância` |
| `test` | Adição ou ajuste de testes | `test(trilateracao): cobrir caso com 3 pontos de acesso` |
| `chore` | Configurações, dependências e manutenção | `chore: adicionar gitignore para modelos locais` |

## 5. Pull Requests e Revisão Obrigatória

- **Vínculo com Issue:** inclua `Closes #<numero>` na descrição do PR quando o PR concluir a issue (isso move o cartão automaticamente no `GTA-Kanban`).
- **Pelo menos 1 revisor:** nenhum Pull Request para `develop` ou `main` pode ser aprovado ou mesclado sem a revisão e aprovação de **pelo menos 1 outro membro** da equipe.
- **Responsabilidade da revisão:** verificar clareza do código/estudo, aderência aos Conventional Commits, ausência de arquivos temporários ou sensíveis e impacto em acessibilidade.

## 6. Boas Práticas de Acessibilidade na Colaboração

Como nossa equipe e nosso público incluem pessoas com deficiência visual:

- Escreva títulos descritivos em issues, PRs e links (evite textos genéricos como "clique aqui" ou "ajuste").
- Evite usar emojis como elemento essencial de significado no texto ou no início de títulos.
- Sempre forneça texto alternativo (`alt`) descritivo ao inserir imagens, capturas de tela ou diagramas.
- Mantenha a hierarquia correta de títulos em Markdown (`#`, `##`, `###`) sem pular níveis, facilitando a navegação por leitor de tela (NVDA, TalkBack, VoiceOver).
