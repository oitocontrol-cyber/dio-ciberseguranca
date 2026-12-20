# Como rodar o DIO Agent em um harness

## O que é necessário

O DIO Agent é definido por arquivos de instrução, não por um servidor Python próprio. Para carregar a especialização em cibersegurança, use um harness compatível com o padrão `AGENTS.md` e abra a pasta raiz do projeto.

Arquivos principais:

- `AGENTS.md`: identidade, regras e catálogo de skills; é o ponto de entrada do agente.
- `agent/persona.md`: tom, valores e atuação defensiva.
- `agent/knowledge/`: conhecimento de contexto da DIO e fundamentos de segurança.
- `skills/`: instruções detalhadas das habilidades, incluindo `vulnerability-analysis/SKILL.md`.
- `CLAUDE.md`: atalho para harnesses Claude Code; aponta para as instruções compartilhadas em `AGENTS.md`.

O `README.md`, `docs/`, `agent/app.py`, `agent/app2.py` e `relatorio.md` são documentação ou material de demonstração. Os dois arquivos Python não iniciam o agente nem são requisitos do harness.

## Instalação e execução

1. Extraia o ZIP mantendo a estrutura de pastas.
2. Instale um harness compatível seguindo a documentação oficial dele. O README do projeto lista opções e seus links.
3. Abra no harness a pasta que contém `AGENTS.md` — não abra somente a pasta `skills/` ou `agent/`.
4. Inicie uma conversa. O harness compatível carrega as instruções do projeto; não é necessário executar `app.py`, `app2.py` ou iniciar um servidor.
5. Para usar a especialização, descreva o objetivo defensivo e compartilhe código próprio ou um cenário autorizado. Inclua o contexto que você já conhece. Se faltar uma informação essencial, a skill pergunta uma coisa por vez.

Exemplo de pedido:

> Quero revisar defensivamente este código que eu controlo. Explique os riscos, diferencie fatos de hipóteses e recomende correções. Se faltar contexto importante, pergunte antes de concluir.

## Usar em Claude Code

Abra a raiz do projeto no Claude Code. O arquivo `CLAUDE.md` do projeto encaminha as instruções para `AGENTS.md`, mantendo uma fonte única para a identidade e as regras do agente.

## Se o harness não carregar as instruções

- Confirme que abriu a raiz correta e que `AGENTS.md` está visível nela.
- Consulte a documentação do harness para verificar se ele lê `AGENTS.md`.
- Se não houver suporte, use um harness compatível ou configure manualmente as instruções do projeto segundo a documentação oficial desse harness.

O pacote não inclui credenciais, tokens ou configuração de conta do harness. Cada pessoa precisa instalar e autenticar seu próprio harness.
