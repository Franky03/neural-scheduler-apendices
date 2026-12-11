# Tabelas de resultados do TCC: escalonamento neural em duas máquinas paralelas

Tabelas de resultados computacionais do Trabalho de Conclusão de Curso de Frankley Kaiky Maia Silva (Engenharia da Computação, UFPB), sobre escalonamento em duas máquinas paralelas com rejeição e manutenção preventiva por um método construtivo neural.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `tabelas.md` | As três tabelas por instância em Markdown, com o melhor valor de cada linha em negrito. |
| `f1_por_instancia.csv` | f1 de cada método em cada uma das 120 instâncias, com as colunas grupo, instância, método, mínimo, média e tempo médio até a melhor solução (TTB, em s), sobre 10 execuções de 12n s. |
| `f1_resumo_por_grupo.csv` | Resumo de f1 por grupo de tamanho, com o número de instâncias em que o método obtém o melhor valor e o desvio percentual médio em relação à média da TSMN. |
| `f2_por_instancia.csv` | f2 de cada método em cada instância, com as mesmas colunas de `f1_por_instancia.csv`, em que o mínimo é o f2 da execução com o melhor par (f1, f2). |
| `f2_resumo_por_grupo.csv` | Resumo de f2 por grupo de tamanho, com as mesmas colunas de `f1_resumo_por_grupo.csv`. |
| `f2_empates_por_instancia.csv` | f2 nas 81 instâncias em que todos os métodos atingem o mesmo melhor f1 (f1*), com as colunas grupo, instância, f1*, método, mínimo, média e k, em que k é o número de execuções, de 10, que atingem f1*. |
| `f2_empates_resumo_por_grupo.csv` | Resumo por grupo de tamanho da tabela de f2 com empate em f1, com as mesmas colunas dos demais resumos. |
| `tabelas_complementares.md` | Tabelas complementares do capítulo de resultados, com a comparação com o f1 ótimo nas 30 instâncias com n = 20 e o tempo médio até a melhor solução por classe de tamanho. |

## Convenções

- Métodos: Neural (sem busca local), Neural + ILS, Guloso + ILS, GRASP + ILS, Aleatório + ILS e TSMN.
- Grupos de tamanho: Pequenas (n = 20), Médias (n = 100 a 110), Grandes (n = 200 a 220) e Muito grandes (n = 300 a 330).
- Nos arquivos CSV, o separador decimal é o ponto e não há separador de milhar.
- Para o método neural, o TTB é o tempo da etapa 1, ao fim da qual f1 está definido.
