# Roteamento de veículos com tempos de viagem estocásticos

**Autora:** Camilla de Oliveira Godoy  
**Disciplina:** Otimização Inteira  
**Instituição:** Universidade Federal de São Paulo (UNIFESP)  
**Professor:** Dr. Horacio Hideki Yanasse  
**Ano:** 2026

## 1. Apresentação do projeto

Este trabalho foi desenvolvido para a disciplina de Otimização Inteira, tendo como referência o artigo:

LAPORTE, G.; LOUVEAUX, F.; MERCURE, H. The Vehicle Routing Problem with Stochastic Travel Times. Transportation Science, v. 26, n. 3, p. 161–170, 1992.

https://doi.org/10.1287/trsc.26.3.161

O objetivo do trabalho é implementar e analisar formulações para o problema de roteamento de veículos com incertezas nos tempos de viagem, minimizando os custos de deslocamento, utilização dos veículos e penalização por excesso de duração.

## 2. Modelos implementados

- **P2:** formulação com identificação dos veículos, na qual o excesso de duração é calculado individualmente para cada veículo e cenário
- **P3:** formulação com variáveis de passagem agregadas, sem identificação dos veículos, exigindo a reconstrução das rotas para calcular o excesso esperado total

Além das formulações originais, foram implementadas duas modificações para P2 e P3:

- Frota variável: permite determinar a quantidade de veículos utilizados
- Velocidades distintas: permite atribuir diferentes velocidades de viagem às arestas

## 3. Ambiente computacional

As implementações foram desenvolvidas utilizando:

- Linguagem: Python no Google Colab
- Solver: SCIP
- Bibliotecas: PySCIPOpt e Matplotlib

A geração dinâmica das restrições é realizada por meio de manipuladores de restrições (Constraint Handlers), integrados ao processo de Branch-and-Cut do SCIP

## 4. Como executar os códigos

### Passo 1 — Acessar o Google Colab

Acesse: https://colab.research.google.com/

### Passo 2 — Abrir o notebook
Baixar o arquivo `.ipynb` e carregar diretamente no Google Colab

### Passo 3 — Definir os parâmetros

Localize a seção 1 do notebook, destinada aos parâmetros e geração das informações dos clientes e rotas.

Nesta parte que as alterações de parâmetros serão feitas conforme o usuário quiser. Podendo trocar, por exemplo, número de clientes, veículos etc. 

### Passo 4 — Executar o notebook

No menu superior do Google Colab, selecione: "Ambiente de execução" → "Executar tudo"

Após a resolução, serão apresentados os resultados numéricos e a representação gráfica das rotas, quando houver solução viável disponível.

## 5. Configuração-base

A configuração-base utilizada nos experimentos esta descrita nos apêndices do relatório disponível na seção [05_documentacao](05_documentacao).

## 6. Como modificar os experimentos

Todos os parâmetros principais estão concentrados na seção 1 dos notebooks.

Para localizar rapidamente um parâmetro, utilize Ctrl + F e pesquise pelo nome indicado abaixo.

### 6.1. Alterar o número de clientes

Pesquisar por: `n =`

As coordenadas, distâncias e arestas serão geradas novamente de acordo com a quantidade de clientes.

### 6.2. Alterar o número de veículos

Pesquisar por: `m =`

Para os modelos de frota fixa, deve-se respeitar a condição:

1 ≤ m ≤ n.

### 6.3. Alterar o número de cenários

Pesquisar por: `S =`

Por padrão, todos os cenários possuem a mesma probabilidade.

Para utilizar probabilidades distintas, altere manualmente a lista `prob`. A quantidade de probabilidades deve corresponder ao número de cenários e sua soma deve ser igual a 1.

### 6.4. Alterar o limite de duração das rotas

Pesquisar por: `B =`

O valor é definido em horas.

### 6.5. Alterar o custo por hora excedente

Pesquisar por: `beta =`

Esse parâmetro representa o custo associado a cada hora que ultrapassa o limite de duração.

### 6.6. Alterar o custo fixo por veículo

Pesquisar por: `custo_fixo =`

Esse parâmetro é especialmente relevante nos experimentos com frota variável, pois influencia a decisão sobre quantos veículos utilizar.

### 6.7. Alterar o custo de deslocamento

Pesquisar por: `custo_km =`

O valor representa o custo por quilômetro percorrido.

### 6.8. Alterar o tempo de atendimento

Pesquisar por: `tempo_atendimento =`

O tempo é definido em horas. Nesse exemplo, cada atendimento possui duração de 15 minutos.

### 6.9. Gerar uma nova instância

Pesquisar por: `semente =`

A alteração da semente gera uma nova distribuição de coordenadas para o depósito e os clientes.

### 6.10. Alterar o limite computacional

Pesquisar por: `limite_segundos =`

O valor é definido em segundos.

O limite utilizado nos experimentos do relatório foi de 300 segundos.

## 7. Experimentos com velocidades distintas

Os notebooks da pasta `03_velocidades_distintas` possuem parâmetros adicionais para a geração das velocidades. A configuração base também está disponível na apêndice do relatório. 

### Alterar a faixa de velocidades

Pesquisar por: `rng_vel.uniform`

Os valores são definidos em km/h. A velocidade-base é gerada individualmente para cada aresta. Em cada cenário, essa velocidade é dividida pelo índice do cenário.

### Alterar a semente das velocidades

Pesquisar por: `semente_velocidades =`

Essa semente é independente da semente utilizada para gerar as coordenadas.

## 8. Identificação das modificações nos códigos

Os notebooks das extensões seguem a estrutura dos modelos originais.

Os principais trechos modificados estão identificados por comentários no código:

```python
#MODIFICAÇÃO-----------------------------

# Trecho modificado

#-----------------------------------------
```

Para localizar essas alterações, utilize Ctrl + F e pesquise por `MODIFICAÇÃO`.

## 9. Reprodução dos experimentos

Para reproduzir os resultados, basta utilizar as configurações disponíveis no apêndice do relatório. 

Para comparar P2 e P3, utilize os mesmos parâmetros, sementes e configurações computacionais nos dois notebooks.

## 10. Interpretação dos resultados

Ao finalizar a otimização, os códigos apresentam indicadores como:

| Indicador | Significado |
|---|---|
| Status SCIP | Condição de encerramento da otimização |
| Tempo de otimização | Tempo utilizado pelo solver |
| conscheck | Número de verificações de soluções candidatas |
| consenfolp | Número de chamadas de imposição das restrições sobre soluções da relaxação linear |
| Nós explorados | Número de nós explorados na árvore de busca |
| Cortes de conectividade | Restrições adicionadas para eliminar sub-rotas |
| Cortes de penalização | Restrições adicionadas para representar corretamente o excesso |
| UB | Melhor custo viável encontrado |
| LB | Limite inferior |
| GAP | Diferença relativa entre os limites |
| Penalidade esperada | Custo esperado das horas excedentes |

Também são apresentadas informações sobre as rotas, suas durações e seus excessos em cada cenário.

### Status da otimização

- `optimal`: o solver comprovou a otimalidade dentro das tolerâncias adotadas.
- `timelimit`: o limite de tempo foi atingido, sem comprovação de otimalidade.

Uma solução viável encontrada no limite de tempo não deve ser interpretada automaticamente como ótima.

## 11. Observações sobre a reprodução

- Os tempos computacionais podem variar conforme os recursos disponibilizados pelo Google Colab
- O relatório apresenta a análise detalhada dos experimentos e suas limitações. Em caso de dúvidas, consulte o relatório

Os registros das execuções estão disponíveis na pasta [04_resultados](04_resultados)

A formulação matemática e a discussão dos resultados estão disponíveis na pasta [05_documentacao](05_documentacao)
