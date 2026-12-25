# Especificação — Estudos Gamificados, versão estática (Comunidade)

Documento de especificação da versão comunitária do sistema de estudos.
A versão completa (com servidor) vive no repositório privado do autor;
esta especificação cobre **somente** a variação estática.

## 1. O que é

Um aplicativo web estático (HTML/CSS/JavaScript gerados uma única vez) que a
pessoa abre no navegador e instala na tela inicial como PWA. Não há servidor
de aplicação, banco de dados externo, contas nem login: **o aparelho da
pessoa é o sistema inteiro.**

## 2. Arquitetura

- **Uma página, quatro frentes** — as mesmas do aplicativo completo:
  Materiais (leitor interno com progresso de leitura), Revisão (pontos-chave
  por lição), Simulado (mecânica de prova real) e Progresso (XP, níveis e
  análise das respostas).
- **Conteúdo embutido na entrega:** os documentos, a revisão e o banco de
  questões daquela pessoa são compilados junto com o aplicativo (pacote de
  conteúdo, ver `content/README.md`). Trocar o conteúdo é gerar uma nova
  entrega do pacote — o motor não muda.
- **Estado no navegador:** progresso de leitura, XP (livro-razão por
  questão), histórico de simulados e tempos por questão ficam no
  armazenamento local do navegador (localStorage/IndexedDB).
- **Exportar/importar progresso:** botão nas configurações que baixa um
  arquivo JSON com todo o estado e o restaura em outro aparelho/navegador.
  Sem isso, trocar de aparelho perde o histórico — por isso é item
  obrigatório, não opcional.
- **Publicação:** arquivos estáticos em qualquer hospedagem de páginas —
  GitHub Pages é a rota padrão (gratuita em repositório público) — ou
  simplesmente abrir a pasta no próprio aparelho.

## 3. Regras do produto (idênticas às da versão completa)

- Leitura e revisão **não rendem XP**; o XP vem só do simulado, uma única
  vez por questão, no primeiro acerto em prova.
- Simulado com mecânica de prova real: 3 minutos por questão; modos por
  módulo (10 questões), por trilha (20) e geral (30); sorteio estratificado
  por grau; sem gabarito durante a prova; em branco conta como erro;
  entrega automática no tempo zero; resultado e revisão só após a entrega.
- Graus e XP por questão: Fácil 10 · Médio 20 · Difícil 35 · Especialista 50.
- Análise das respostas: aproveitamento por grau e por módulo, tempo médio
  por questão (geral, acertos, erros), alertas de provável chute (<15s) e de
  dificuldade real (erro com tempo muito acima da média).
- Questões sempre sobre o **tema** do material, nunca sobre o documento em
  si; gabaritos distribuídos entre as posições das alternativas.

## 4. Limites declarados (o que esta versão não faz)

- **Sem sincronização entre aparelhos:** o estado vive em um navegador;
  a ponte é o exportar/importar manual.
- **Sem painel para terceiros:** ninguém acompanha o estudo da pessoa à
  distância — acompanhamento exige servidor (território da versão completa).
- **Sem proteção de gabarito por servidor:** as respostas ficam no pacote
  entregue; adequado para estudo pessoal, não para exame oficial.
- **Limpeza de dados do navegador apaga o estado** se a pessoa não tiver
  exportado o progresso — a interface avisa isso nas configurações.

## 5. Entrega ao cliente (montagem)

1. Cliente entrega os materiais (documentos, PDFs, apostilas).
2. Montagem: documentos viram trilhas e lições; revisão por pontos-chave é
   escrita a partir do texto; o banco de questões é elaborado por tema e
   grau, validado por contagem e distribuição.
3. Geração do pacote estático personalizado e publicação no espaço da
   pessoa (repositório dela ou arquivo entregue).
4. A pessoa instala na tela inicial e estuda; o progresso é dela, no
   aparelho dela.
5. Atualizações de conteúdo = nova montagem do pacote, como entrega
   seguinte.

## 6. Critérios de sucesso desta versão

1. Abrir o pacote publicado no celular, instalar na tela inicial e estudar
   sem nenhuma configuração técnica pela pessoa.
2. Ler um documento até o fim, fazer um simulado completo e ver a análise —
   tudo funcionando sem internet após a primeira abertura (cache do PWA).
3. Exportar o progresso, abrir em outro navegador e importar sem perder
   XP, histórico nem leitura.
4. Nenhum dado da pessoa sai do aparelho em nenhum fluxo.
