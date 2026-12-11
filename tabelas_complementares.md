# Tabelas complementares do capítulo de resultados

Estas tabelas estavam no corpo do TCC e saíram para encurtar o documento. O texto do capítulo de resultados traz os principais números de cada uma. Convenções como nas demais tabelas: média de 10 execuções por instância; V/E/D = vitórias, empates e derrotas.

## Comparação com o f1 ótimo nas 30 instâncias com n = 20

| Método | Ótimo em ao menos uma execução | Ótimo em todas as execuções | Execuções no ótimo | Gap médio para o ótimo (%) |
|---|---:|---:|---:|---:|
| Neural | 28/30 | 24/30 | 270/300 | 0,235 |
| ILS (qualquer construtor) | 30/30 | 30/30 | 300/300 | 0 |
| TSMN | 21/30 | 14/30 | 162/300 | 3,033 |

## Tempo médio até a melhor solução (s), por classe de tamanho

Média de 1.200 execuções por método (300 por classe). Para os métodos com ILS, inclui o tempo de construção da solução inicial. O tempo considera também as melhoras em f2, por menores que sejam.

| Método | n = 20 | n ≈ 100 | n ≈ 200 | n ≈ 300 |
|---|---:|---:|---:|---:|
| Neural | 0,1 | 1,2 | 3,0 | 5,8 |
| Neural + ILS | 0,1 | 1.032,3 | 2.076,4 | 766,8 |
| Guloso + ILS | 0,0 | 1.105,2 | 2.480,3 | 3.493,4 |
| GRASP + ILS | 0,1 | 1.091,8 | 2.476,9 | 3.481,3 |
| Aleatório + ILS | 0,0 | 1.104,5 | 2.489,5 | 3.455,4 |
| TSMN | 3,5 | 40,0 | 96,8 | 414,4 |
| Tempo limite (12n, média) | 240 | 1.260 | 2.520 | 3.780 |
