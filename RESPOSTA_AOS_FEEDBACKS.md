# Resposta aos feedbacks dos Entregáveis 1 a 3

Este documento mostra, para cada feedback recebido, o que mudou no projeto e onde encontrar.
Tudo pode ser visto direto no navegador, sem baixar arquivos:

- **Site do projeto:** <https://samunv192.github.io/projeto_juros_bolsa-git/>
- **Código, dados e histórico:** <https://github.com/samunv192/projeto_juros_bolsa-git>

## Entregável 1 — coleta de dados

> "OK, coletou os dados, mas não há nenhum documento que diga o que irão fazer. Sempre lembrar
> que é um produto, tem que ter utilidade e tem que ser no formato de tutorial para quem não
> entende muito poder usar."

**O que fizemos**

- **Documento do projeto:** o [README](README.md) apresenta a pergunta, as quatro hipóteses, os
  resultados, a estrutura das pastas e como reproduzir tudo. A
  [página inicial do site](https://samunv192.github.io/projeto_juros_bolsa-git/) resume o projeto
  em uma tela e indica por onde cada tipo de leitor deve começar.
- **Produto com utilidade:** o [painel interativo](https://samunv192.github.io/projeto_juros_bolsa-git/painel/painel.html)
  permite escolher período, setores e janela de análise e responde a perguntas práticas: qual
  setor rendeu mais, quanto oscilou, se valeu mais que a renda fixa (Selic) e o quanto cada setor
  e cada ação reage aos juros.
- **Formato de tutorial para quem não domina o assunto:**
  - o painel tem uma aba **"Como ler"** com glossário sem jargão e notas explicativas em cada aba;
  - o [tutorial](https://samunv192.github.io/projeto_juros_bolsa-git/relatorio/tutorial.html)
    começa com um glossário e indica o painel para quem não programa; para quem programa, ensina
    passo a passo, do dado bruto à regressão, com o código executado e conferido contra a base
    oficial;
  - o [relatório](https://samunv192.github.io/projeto_juros_bolsa-git/relatorio/relatorio.html)
    abre com um resumo executivo de 1 página.

## Entregável 2 — base de dados

> "Continuou na base, andamos muito pouco, precisa melhorar bem." (com o dashboard de exemplo)

**O que fizemos**

- **Análise completa (Entregável 3):** estatística descritiva, correlações defasadas, regressões
  com controle pelo Ibovespa e erros-padrão de Newey-West, teste das quatro hipóteses e testes de
  robustez ação por ação.
- **Relatório de mercado (Entregável 4):** resumo executivo, metodologia, resultados, implicações
  para o investidor e limitações, em HTML e PDF.
- **Painel inspirado no exemplo:** como o dashboard de referência, o painel tem controles na
  barra lateral e abas temáticas, com definições dos indicadores. Adaptamos o conteúdo à nossa
  pergunta:

  | Exemplo (carteira de ETFs) | Nosso painel (setores e Selic) |
  |---|---|
  | Escolha de ativos, pesos e datas | Escolha de setores, período e janela móvel |
  | Retornos e estatísticas móveis | Retorno acumulado, volatilidade móvel e drawdown |
  | Sharpe, Sortino e comparação com benchmark | Sharpe e Sortino contra a **Selic** (renda fixa) e comparação com o Ibovespa |
  | Aba de definições | Aba "Como ler", com glossário |
  | — | **Sensibilidade à Selic** (período completo e janela móvel) e análise **por ação** |

  Diferente do exemplo, o painel não precisa de servidor Shiny: os cálculos rodam no próprio
  navegador, o que permite publicá-lo gratuitamente no GitHub Pages.

## Entregável 3 — análise

> "Não consigo fazer o download, não seria melhor criar um GitHub e começar a trabalhar com ele.
> Poderia postar o relatório ou HTML que estão pensando em fazer. Explicar como estão pensando em
> desenvolver o trabalho a partir desse ponto!"

**O que fizemos**

- **GitHub:** todo o projeto está em <https://github.com/samunv192/projeto_juros_bolsa-git>, com
  o histórico de versões.
- **Relatório e HTML publicados:** o site (GitHub Pages) mostra o painel, o relatório e o
  tutorial direto no navegador; os PDFs podem ser abertos pelo mesmo site.
- **Como o trabalho se desenvolveu a partir daquele ponto:**
  1. revisamos a análise (correções de gráficos, teste do efeito em cada ciclo de juros e
     robustez ação por ação, que mostrou que o efeito do varejo vem da MGLU3);
  2. escrevemos o relatório de mercado e o tutorial, com uma revisão cruzada que conferiu cada
     número do texto contra as tabelas de resultados;
  3. construímos o painel interativo e publicamos tudo no GitHub Pages.

## Principais resultados

- Só o **varejo** mostrou reação significativa à Selic, e ela vem de uma única ação (MGLU3);
  sem ela, o efeito desaparece.
- **Bancos** e **utilities** não mostraram sensibilidade detectável aos juros; os bancos
  amplificam a bolsa (beta de 1,30) e as utilities a acompanham quase 1 para 1.
- Não encontramos diferença significativa entre a reação a altas e a cortes da Selic.
- Conclusão: nesta amostra, a sensibilidade a juros apareceu em uma empresa, e não em um setor
  inteiro.

## Possíveis extensões

- Cestas maiores ou ponderadas por valor de mercado, para uma visão mais setorial.
- Usar a **surpresa** das decisões do Copom (decisão menos a expectativa do Boletim Focus) no
  lugar da variação realizada da Selic.
- Atualizar os dados periodicamente (o projeto já tem a opção `BAIXAR_DADOS` no `rodar_tudo.R`).
