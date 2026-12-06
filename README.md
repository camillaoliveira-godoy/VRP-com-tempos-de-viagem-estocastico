# Roteamento de veículos com tempos de viagem estocásticos

**Autora:** Camilla de Oliveira Godoy  
**Disciplina:** Otimização Inteira  
**Instituição:** Universidade Federal de São Paulo (UNIFESP)  
**Professor:** Dr. Horacio Hideki Yanasse  
**Ano:** 2026

## 1. Apresentação do projeto

Este trabalho foi desenvolvido para a disciplina de Otimização Inteira, tendo como referência o artigo:

LAPORTE, G.; LOUVEAUX, F.; MERCURE, H. The Vehicle Routing Problem with Stochastic Travel Times. Transportation Science, v. 26, n. 3, p. 161–170, 1992.

[ Acesso ao artigo original ](https://doi.org/10.1287/trsc.26.3.161)

O objetivo do trabalho é implementar e analisar formulações matemáticas para o problema de roteamento de veículos considerando incertezas nos tempos de viagem, minimizando os custos de deslocamento, utilização dos veículos e penalização por excesso de duração.

## 2. Modelos implementados

- **P2:** formulação com identificação dos veículos, na qual o excesso de duração é calculado individualmente para cada veículo e cenário.
- **P3:** formulação com variáveis de passagem agregadas, sem identificação dos veículos, exigindo a reconstrução das rotas para calcular o excesso esperado total.

O modelo P1 foi estudado teoricamente, mas não implementado neste trabalho.

Além das formulações originais, foram implementadas duas modificações:

- Frota variável: permite determinar a quantidade de veículos utilizados.
- Velocidades distintas: permite atribuir diferentes velocidades de viagem às arestas.

## 3. Organização do repositório

    01_modelo_original/
        P2_original.ipynb
        P3_original.ipynb

    02_frota_variavel/
        P2_frota_variavel.ipynb
        P3_frota_variavel.ipynb

    03_velocidades_distintas/
        P2_velocidades_distintas.ipynb
        P3_velocidades_distintas.ipynb

    04_resultados/
        Registros das execuções em PDF
        imagens/

    05_documentacao/
        Relatório e apresentação final

    README.md

## 4. Ambiente computacional

As implementações foram desenvolvidas utilizando:

- Python;
- Google Colab;
- SCIP;
- PySCIPOpt;
- Matplotlib.

A geração dinâmica das restrições é realizada por meio de manipuladores de restrições (Constraint Handlers), integrados ao processo de Branch-and-Cut do SCIP.

Não é necessária a instalação de programas no computador para executar os notebooks pelo Google Colab.

## 5. Como executar os códigos

### Passo 1 — Acessar o Google Colab

Acesse: https://colab.research.google.com/

### Passo 2 — Abrir o notebook
Selecione a opção GitHub na janela de abertura de notebooks e selecione o notebook correspondente ao modelo desejado.
Também é possível baixar o arquivo `.ipynb` e carregá-lo diretamente no Google Colab.

### Passo 3 — Instalar a biblioteca

Execute a célula de instalação do PySCIPOpt:

```python
%pip install pyscipopt
```

### Passo 4 — Definir os parâmetros

Localize a seção 1 do notebook, destinada aos parâmetros e à geração dos dados.

Modifique os valores de acordo com o experimento desejado.

### Passo 5 — Executar o notebook

No menu superior do Google Colab, selecione:

Ambiente de execução → Executar tudo.

Após a resolução, serão apresentados os resultados numéricos e a representação gráfica das rotas, quando houver solução viável disponível.

## 6. Configuração-base

A configuração-base utilizada nos experimentos é:

```python
n = 10
m = 3
S = 2
prob = [1 / S] * S

B = 6.0
beta = 5.0

custo_fixo = 0.0
custo_km = 1.0
tempo_atendimento = 0.0

semente = 10
limite_segundos = 300
```

### 6.1. Descrição dos parâmetros

| Parâmetro | Descrição | Valor-base |
|---|---|---|
| `n` | Número de clientes | 10 |
| `m` | Número de veículos disponíveis | 3 |
| `S` | Número de cenários | 2 |
| `prob` | Probabilidades dos cenários | 0,5 e 0,5 |
| `B` | Limite de duração por rota | 6 h |
| `beta` | Custo por hora excedente | 5 u.m./h |
| `custo_fixo` | Custo por veículo utilizado | 0 u.m. |
| `custo_km` | Custo por quilômetro percorrido | 1 u.m./km |
| `tempo_atendimento` | Tempo de atendimento por cliente | 0 h |
| `semente` | Semente das coordenadas | 10 |
| `limite_segundos` | Limite de tempo da otimização | 300 s |

Nos modelos de frota fixa, os `m` veículos devem ser utilizados.

Nos modelos de frota variável, `m` representa a quantidade máxima de veículos disponíveis.

## 7. Como modificar os experimentos

Todos os parâmetros principais estão concentrados na seção 1 dos notebooks.

Para localizar rapidamente um parâmetro, utilize Ctrl + F e pesquise pelo nome indicado abaixo.

### 7.1. Alterar o número de clientes

Pesquisar por: `n =`

Exemplo:

```python
n = 15
```

As coordenadas, distâncias e arestas serão geradas novamente de acordo com a quantidade de clientes.

### 7.2. Alterar o número de veículos

Pesquisar por: `m =`

Exemplo:

```python
m = 5
```

Para os modelos de frota fixa, deve-se respeitar a condição:

1 ≤ m ≤ n.

### 7.3. Alterar o número de cenários

Pesquisar por: `S =`

Exemplo:

```python
S = 4
prob = [1 / S] * S
```

Por padrão, todos os cenários possuem a mesma probabilidade.

Para utilizar probabilidades distintas, altere manualmente a lista `prob`.

Exemplo:

```python
S = 3
prob = [0.5, 0.3, 0.2]
```

A quantidade de probabilidades deve corresponder ao número de cenários e sua soma deve ser igual a 1.

### 7.4. Alterar o limite de duração das rotas

Pesquisar por: `B =`

```python
B = 8.0
```

O valor é definido em horas.

### 7.5. Alterar o custo por hora excedente

Pesquisar por: `beta =`

```python
beta = 20.0
```

Esse parâmetro representa o custo associado a cada hora que ultrapassa o limite de duração.

### 7.6. Alterar o custo fixo por veículo

Pesquisar por: `custo_fixo =`

```python
custo_fixo = 30.0
```

Esse parâmetro é especialmente relevante nos experimentos com frota variável, pois influencia a decisão sobre quantos veículos utilizar.

### 7.7. Alterar o custo de deslocamento

Pesquisar por: `custo_km =`

```python
custo_km = 2.0
```

O valor representa o custo por quilômetro percorrido.

### 7.8. Alterar o tempo de atendimento

Pesquisar por: `tempo_atendimento =`

```python
tempo_atendimento = 0.25
```

O tempo é definido em horas. Nesse exemplo, cada atendimento possui duração de 15 minutos.

### 7.9. Gerar uma nova instância

Pesquisar por: `semente =`

```python
semente = 20
```

A alteração da semente gera uma nova distribuição de coordenadas para o depósito e os clientes.

### 7.10. Alterar o limite computacional

Pesquisar por: `limite_segundos =`

```python
limite_segundos = 600
```

O valor é definido em segundos.

O limite utilizado nos experimentos do relatório foi de 300 segundos.

## 8. Experimentos com velocidades distintas

Os notebooks da pasta `03_velocidades_distintas` possuem parâmetros adicionais para a geração das velocidades.

### Alterar a faixa de velocidades

Pesquisar por: `rng_vel.uniform`

Configuração-base:

```python
velocidade_base[i, j] = rng_vel.uniform(45, 55)
```

Exemplo de alteração:

```python
velocidade_base[i, j] = rng_vel.uniform(30, 70)
```

Os valores são definidos em km/h.

A velocidade-base é gerada individualmente para cada aresta. Em cada cenário, essa velocidade é dividida pelo índice do cenário.

### Alterar a semente das velocidades

Pesquisar por: `semente_velocidades =`

```python
semente_velocidades = 42
```

Essa semente é independente da semente utilizada para gerar as coordenadas.

## 9. Identificação das modificações nos códigos

Os notebooks das extensões seguem a estrutura dos modelos originais.

Os principais trechos modificados estão identificados por comentários no código:

```python
#MODIFICAÇÃO-----------------------------

# Trecho modificado

#-----------------------------------------
```

Para localizar essas alterações, utilize Ctrl + F e pesquise por `MODIFICAÇÃO`.

## 10. Reprodução dos experimentos

Para reproduzir os resultados, mantenha a configuração-base e altere os parâmetros indicados nas tabelas abaixo.

### Modelo original

| Experimento | Parâmetro alterado |
|---|---|
| Instância base | Configuração-base |
| Número de clientes | n = 15 e 20 |
| Limite de duração | B = 4 e 8 |
| Número de cenários | S = 3 e 4 |

### Frota variável

| Experimento | Parâmetro alterado |
|---|---|
| Instância base | Configuração-base |
| Penalidade | beta = 10, 20 e 100 |
| Custo fixo | custo_fixo = 10 e 30 |
| Maior dificuldade | n = 15, m = 5, S = 4, beta = 100, custo_fixo = 30 |

### Velocidades distintas

| Experimento | Parâmetro alterado |
|---|---|
| Instância base | Faixa de 45 a 55 km/h |
| Faixa de velocidade | 40–60 e 30–70 km/h |
| Número de clientes | n = 15 e 20 |
| Maior dificuldade | n = 20, S = 4, faixa de 30–70 km/h |

Para comparar P2 e P3, utilize os mesmos parâmetros, sementes e configurações computacionais nos dois notebooks.

Após qualquer alteração nos parâmetros, execute novamente todas as células do notebook.

## 11. Interpretação dos resultados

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

## 12. Observações sobre a reprodução

- Os dados utilizados são sintéticos.
- As sementes permitem reproduzir a geração das instâncias.
- Os tempos computacionais podem variar conforme os recursos disponibilizados pelo Google Colab.
- O presolve e as reduções duais fortes foram desativados nas implementações.
- O relatório apresenta a análise detalhada dos experimentos e suas limitações.

Os registros das execuções estão disponíveis na pasta [04_resultados](04_resultados).

A formulação matemática e a discussão dos resultados estão disponíveis na pasta [05_documentacao](05_documentacao).
