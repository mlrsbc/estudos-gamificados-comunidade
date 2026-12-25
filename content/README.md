# content — o pacote de conteúdo de cada pessoa

O motor é um só; o que muda de pessoa para pessoa é este pacote. Os formatos
são os mesmos do aplicativo completo, para a mesma validação servir aos dois:

- `documentos/` — os materiais em Markdown, um arquivo por documento, na
  ordem de estudo, agrupados por trilha.
- `revisao/revisao.json` — as lições (seções dos documentos), cada uma com
  `id`, `modulo`, `trilha`, `ordem`, `titulo`, `resumo` e `pontos`
  (3 a 6 pontos-chave por lição; nenhuma lição vazia).
- `questoes/questoes.json` — o banco de questões, cada uma com `id`,
  `modulo`, `trilha`, `licao`, `grau`, `xp`, `enunciado`, 4 `alternativas`,
  `correta` (0–3) e `justificativa`. Distribuição de referência por grau:
  Fácil 38 · Médio 43 · Difícil 28 · Especialista 13 a cada 122 questões;
  XP por grau 10/20/35/50; questões sempre sobre o tema, nunca sobre o
  documento.

**Regra de privacidade:** o pacote de um cliente **não** é versionado neste
repositório público. Ele é gerado na montagem e entregue no espaço da
própria pessoa. Aqui ficam apenas o contrato de formato e, quando houver,
um pacote de exemplo fictício, rotulado como exemplo.
