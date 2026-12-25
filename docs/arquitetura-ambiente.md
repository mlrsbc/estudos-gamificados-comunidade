# Arquitetura de ambiente — Comunidade (versão estática)

Desenho do ambiente de execução da versão comunitária, no padrão de mercado
para distribuir um aplicativo estático pessoal: **repositório-modelo
(template), uma instância por pessoa, hospedagem estática gratuita e nenhum
servidor para cair.** Complementa `docs/especificacao.md` (o produto); este
documento cobre o ambiente (onde roda, como chega à pessoa, como se mantém).

## 1. Topologia

```mermaid
flowchart LR
    subgraph Fonte["Repositório-modelo (este repo, público)"]
        MOTOR["Motor estático<br/>Materiais · Revisão · Simulado · Progresso"]
        CONTRATO["Contrato do pacote<br/>de conteúdo"]
    end
    subgraph Pessoa["Instância da pessoa (repo próprio dela)"]
        PACOTE["Pacote de conteúdo dela<br/>documentos · revisão · questões"]
        PAGES["GitHub Pages<br/>HTTPS + CDN"]
        PACOTE --> PAGES
        MOTORC["Cópia do motor"] --> PAGES
    end
    APARELHO["Aparelho da pessoa<br/>PWA instalado<br/>estado local + exportar/importar"]
    MONTAGEM["Montagem (serviço do Mauricio)<br/>material bruto → pacote validado"]

    MOTOR -. "Use this template / kit" .-> MOTORC
    CONTRATO -. "formato" .-> PACOTE
    MONTAGEM -. "entrega feita para a pessoa" .-> Pessoa
    PAGES --> APARELHO
```

## 2. Decisões do desenho

| Tema | Decisão | Por quê (padrão de mercado) |
|---|---|---|
| Distribuição | Este repositório marcado como **template** do GitHub | "Use this template" é o mecanismo padrão para cada pessoa nascer com a própria cópia, dona do próprio espaço — sem conta em plataforma de terceiros e sem custo. |
| Hospedagem | **GitHub Pages** da instância de cada pessoa | Gratuito em repositório público, HTTPS automático, CDN global e nada para administrar: página estática não cai por sobrecarga de servidor — não há servidor. |
| Instância | **Uma por pessoa**, no GitHub dela | Isolamento total por desenho: o conteúdo e o progresso de uma pessoa nunca encostam nos de outra. Privacidade vira arquitetura, não promessa. |
| Estado | No navegador da pessoa (localStorage/IndexedDB) + **exportar/importar** em arquivo JSON | Sem servidor, o aparelho é o banco. O exportar/importar é a ponte oficial entre aparelhos e a proteção contra limpeza do navegador. |
| Conteúdo | Pacote compilado junto da entrega (documentos, revisão e questões nos formatos de `content/README.md`) | O motor é um só e estável; o que muda por pessoa é o pacote. A mesma validação de conteúdo do aplicativo completo confere o pacote antes de publicar. |
| Atualização do motor | Versões com número (SemVer) e CHANGELOG neste repositório | Instâncias são cópias independentes: atualizar é a pessoa (ou a montagem) substituir os arquivos do motor pelos da nova versão — o pacote de conteúdo e o progresso exportado não são tocados. O limite é declarado: não há atualização automática central, porque não há centro. |
| Offline | Service worker cacheando a casca e o conteúdo da entrega | Depois da primeira abertura, estudar não depende de internet — coerente com "roda na casa da pessoa". |

## 3. Os dois caminhos de entrada da pessoa

**Caminho Kit (faça você mesmo).** A pessoa usa o template, cria o próprio
repositório, monta o pacote de conteúdo seguindo o contrato e as instruções,
e ativa o GitHub Pages. Custo dela: zero. Exige disposição técnica mínima —
o kit documenta o passo a passo na tela, em sequência.

**Caminho Montagem (serviço).** A pessoa entrega o material bruto; a
montagem produz o pacote validado, publica a instância pronta no espaço
dela e devolve o link para instalar. Ela não toca em nada técnico. É o
degrau pago; pacotes novos de conteúdo são montagens seguintes.

## 4. Estabilidade, neste formato

- **Nada para cair:** sem servidor de aplicação e sem banco compartilhado,
  os modos de falha clássicos (processo morto, banco corrompido, conta
  suspensa de plataforma) não existem. O Pages é CDN: a disponibilidade é a
  do próprio GitHub.
- **O risco real é local** — a pessoa limpar os dados do navegador sem ter
  exportado o progresso. Mitigação desenhada: aviso nas configurações,
  exportar em destaque na tela de Progresso e a instrução de exportar após
  cada simulado importante, escrita no kit e na montagem.
- **Reprodutibilidade:** qualquer instância pode ser regenerada a partir do
  template + pacote de conteúdo; nada existe só "no ar".

## 5. Fronteiras com os outros projetos

- A **versão privada completa** (servidor, contas, progresso no servidor) é
  outro repositório e outro ambiente — este desenho não a substitui.
- A **Comunidade IA** é outro projeto (curadoria de IA), sem relação com
  este ambiente.
- Conteúdo de cliente **nunca** entra neste repositório público: vive só na
  instância da própria pessoa.
