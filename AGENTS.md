# AGENTS.md

Guia compartilhado para agentes de desenvolvimento (Cursor Cloud Agents e Codex) e para pessoas. Ambos os agentes leem este arquivo; mantenha-o atualizado.

## Projeto

**backend-pre-cadastro-leads** — Backend de pré-cadastro de leads para campanhas de marketing massivas (Java 17, Spring Boot 3.x, Kafka/Kafka Streams, PostgreSQL, arquitetura hexagonal).

### Stack e estrutura

- Java 17, Spring Boot 3.x, Maven (`pom.xml` na raiz)
- Mensageria: Apache Kafka (`docker-compose.kafka.yml`)
- Persistência: PostgreSQL via JPA
- Container: `Dockerfile`; coleções de requisições em `collections/`

### Comandos

```bash
./mvnw -B verify
./mvnw spring-boot:run
```

IntelliJ: Abra a pasta raiz no IntelliJ (projeto Maven, JDK 17).

## Regras do projeto

- Pacotes: `domain`, `application.port.in`, `application.port.out`, `application.service`, `adapter.in.web`, `adapter.out.persistence`, `adapter.out.kafka`. Dependências sempre apontam para dentro (adapters -> application -> domain).
- Mudanças em tópicos ou contratos Kafka devem ser registradas em `docs/EVOLUCAO.md`.

## Fluxo de trabalho dos agentes

Cursor e Codex trabalham em conjunto, sem se atropelar:

1. **Nunca commitar direto na `main`.** Todo trabalho acontece em branch própria e entra por Pull Request.
2. **Branches por agente:**
   - Cursor: `cursor/<descricao-curta>-<sufixo>`
   - Codex: `codex/<descricao-curta>`
   - Use letras minúsculas e hífens.
3. **Commits automáticos e pequenos:** um commit por etapa lógica já validada (build/testes locais passando), usando Conventional Commits em português, por exemplo `feat: adiciona validação de lote` ou `fix: corrige cálculo de estoque`.
4. **Pull Request:** abra um PR por branch usando o template em `.github/pull_request_template.md`. O CI (quando existir) deve passar antes do merge. O merge é feito por uma pessoa.
5. **Antes de começar:** `git fetch origin`, leia o PR e a branch abertos pelo outro agente e o histórico em `docs/EVOLUCAO.md`. Se houver trabalho sobreposto, rebaseie sobre a `main` ou combine a divisão no PR.
6. **Registro de evolução:** ao concluir uma entrega, acrescente uma entrada em `docs/EVOLUCAO.md` (data, agente, resumo, PR). Isso garante que o próximo agente entenda o que mudou e por quê.
7. **Segredos:** nunca commite credenciais, tokens, `.env` ou dados reais. Se encontrar algum, avise no PR e não replique o valor.
8. **Mudanças arriscadas** (migrações de banco, contratos públicos, infraestrutura, segurança) devem ser descritas no PR e exigem revisão humana.

## Definição de pronto

- Compila e os testes existentes passam.
- Código novo relevante tem teste.
- Documentação e `docs/EVOLUCAO.md` atualizados.
- PR descreve o que mudou, como testar e riscos.
