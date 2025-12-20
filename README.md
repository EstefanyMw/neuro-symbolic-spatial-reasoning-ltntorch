# Trabalho Final: Raciocínio Espacial Neuro-Simbólico com LTNtorch
**Disciplina:** Fundamentos de Inteligência Artificial (FIA)  
**Professor:** Edjard Mota

**Link para colab:** https://colab.research.google.com/drive/1Csos-SRBjNyridRCSpL-6Pl2Fl5e5PJo?usp=sharing

## 👥 Equipe
• Airton  Nascimento da Silveira Filho  
• Estefany Licinha Mendes da Silva  
• Karen Juliana Báez González  
• Luna Veiga Horta Braga  
• Rebeca Gabrielle Xavier Martins de Mello  
• Samuel Davi Silva de Lima Chagas  

## 📋 Sumário  
1. [Raciocínio Neuro-Simbólico (NeSy) e Logic Tensor Networks (LTN)](#1-Raciocínio-Neuro-Simbólico-(NeSy)-e-Logic-Tensor-Networks-(LTN))
2. [Dataset CLEVR Simplificado](#2-Dataset-CLEVR-Simplificado)

## 1. Raciocínio Neuro-Simbólico (NeSy) e Logic Tensor Networks (LTN)  

### Raciocínio Neuro-Simbólico (NeSy)  
A **Inteligência Artificial Neuro-Simbólica** é uma abordagem que combina a aprendizagem profunda com o raciocínio lógico para criar sistemas mais eficientes e que superam as limitações de cada abordagem individual.  

A abordagem Neuro-Simbólica (NeSy) permite que conhecimento prévio seja incorporado ao modelo por meio de regras lógicas explícitas, garantindo que as decisões produzidas sejam interpretáveis, consistentes e semanticamente coerentes. Como o processo de aprendizado é guiado por axiomas e restrições lógicas, a dependência de grandes volumes de dados é significativamente reduzida. O resultado é um sistema que não apenas aprende padrões a partir dos dados, mas também raciocina de forma explícita, estruturada e transparente.  

Na arquitetura NeSy, há uma camada simbólica, onde são definidas as fórmulas de Lógica de Primeira Ordem e os axiomas que descrevem o domínio do problema. Essa camada simbólica é então traduzida para uma representação tensorial diferenciável, compatível com redes neurais. Durante o treinamento, o processo de backpropagation ajusta os parâmetros dos modelos neurais de modo a maximizar o grau de satisfação das fórmulas lógicas, estabelecendo um ciclo de aprendizado orientado por conhecimento estruturado e restrições semânticas.  

### Logic Tensor Networks (LTN)  
O **Logic Tensor Networks** é um framework neuro-simbólico que integra lógica de primeira ordem com aprendizado profundo, permitindo que redes neurais aprendam respeitando restrições lógicas.  

Uma LTN é composta pelos seguintes **elementos principais**:   
- **Domínio de Objetos**  
Conjunto de entidades sobre as quais o raciocínio é realizado. Neste projeto, os objetos são representados por vetores de características que descrevem posição, cor, forma e tamanho.
  
- **Constantes e Variáveis**  
Referem-se aos objetos do domínio e são usadas para instanciar as fórmulas lógicas.

- **Predicados Diferenciáveis**  
Funções que mapeiam objetos (ou pares/triplas de objetos) para valores contínuos em [0,1].    
São implementados como redes neurais, por exemplo:  
  1. Predicados de propriedades: isSquare(x), isCircle(x), isBig(x)  
  2. Predicados relacionais: leftOf(x, y), closeTo(x, y), inBetween(x, y, z)
  
- **Conectivos Lógicos Fuzzy**  
Operadores como AND (∧), OR (∨), NOT (¬) e IMPLICAÇÃO (⇒) são definidos por funções fuzzy contínuas, permitindo composição diferenciável das fórmulas.

- **Quantificadores Lógicos**
Os quantificadores permitem expressar regras globais sobre todos ou alguns objetos, por exemplo:  
  1. Universal (∀): "Para todo x, P(x) é verdadeiro"  
  2. Existencial (∃): "Existe algum x tal que P(x)"

- **Base de Conhecimento (Knowledge Base – KB)**  
Conjunto de fórmulas lógicas que codificam o conhecimento simbólico do problema, como restrições espaciais, taxonômicas e relacionais.

- **Função de Satisfação (Satisfiability)**  
Cada fórmula possui um grau de satisfação contínuo em [0,1]. O treinamento busca maximizar a satisfatibilidade agregada da base de conhecimento, ajustando os parâmetros dos predicados neurais.  

## 2. Dataset CLEVR Simplificado
Inspirado no dataset **CLEVR**, este projeto utiliza uma **versão simplificada**, focada em vetores de características, evitando o uso de imagens e reduzindo o custo computacional.  

Cada objeto do cenário é representado por um vetor de 11 dimensões, contendo atributos espaciais e semânticos:  
| Índice | Descrição |
|--------|-----------|
| 0, 1   | Posição *(x, y)* normalizada no intervalo [0, 1] |
| 2–4   | Cor (One-Hot): Vermelho, Verde, Azul |
| 5–9   | Forma (One-Hot): Círculo, Quadrado, Cilindro, Cone, Triângulo |
| 10    | Tamanho: Pequeno (0.0) ou Grande (1.0) |  

### Características do Dataset  
- Os objetos são gerados aleatoriamente a cada execução;  
- Cada cena contém 25 objetos, distribuídos em um espaço 2D;  
- As representações permitem aplicar predicados lógicos diferenciáveis, como:  
  - isSquare(x), isCircle(x), isBig(x)  
  - leftOf(x, y), rightOf(x, y), closeTo(x, y)  
  - Consultas existenciais e universais com quantificadores.

Esse formato possibilita avaliar raciocínio simbólico, satisfação lógica e generalização em múltiplos cenários aleatórios, conforme especificado no trabalho.  

# Trabalho Final: Raciocínio Espacial Neuro-Simbólico com LTNtorch
**Disciplina:** Fundamentos de Inteligência Artificial (FIA)  
**Professor:** Edjard Mota

**Link para colab:** https://colab.research.google.com/drive/1Csos-SRBjNyridRCSpL-6Pl2Fl5e5PJo?usp=sharing

## 👥 Equipe
• Airton  Nascimento da Silveira Filho  
• Estefany Licinha Mendes da Silva  
• Karen Juliana Báez González  
• Luna Veiga Horta Braga  
• Rebeca Gabrielle Xavier Martins de Mello  
• Samuel Davi Silva de Lima Chagas  

## 📋 Sumário  
1. [Raciocínio Neuro-Simbólico (NeSy) e Logic Tensor Networks (LTN)](#1-raciocínio-neuro-simbólico-nesy-e-logic-tensor-networks-ltn)
2. [Dataset CLEVR Simplificado](#2-dataset-clevr-simplificado)
3. [Valor de Satisfação das Fórmulas Lógicas no Conjunto de Teste](#3-valor-de-satisfação-das-fórmulas-lógicas-no-conjunto-de-teste)
   - 3.1 [Avaliação do Predicado LeftOf](#31-avaliação-do-predicado-leftof)
   - 3.2 [Avaliação do Predicado InBetween](#32-avaliação-do-predicado-inbetween)
   - 3.3 [Avaliação de Restrições Universais](#33-avaliação-de-restrições-universais)
   - 3.4 [Interpretação dos Resultados](#34-interpretação-dos-resultados)
4. [Resultados Experimentais com Múltiplas Execuções](#4-resultados-experimentais-com-múltiplas-execuções)
   - 4.1 [Consultas Existenciais (LeftOf)](#41-resultados-para-consultas-existenciais-leftof)
   - 4.2 [Consultas Existenciais (InBetween)](#42-resultados-para-consultas-existenciais-inbetween)
   - 4.3 [Restrições Universais](#43-resultados-para-restrições-universais)
5. [Explicação do Raciocínio Lógico (Ponto Extra)](#5-explicação-do-raciocínio-lógico-ponto-extra)
   - 5.1 [Raciocínio em Consultas Existenciais (LeftOf)](#51-raciocínio-em-consultas-existenciais-leftof)
   - 5.2 [Raciocínio em Consultas Ternárias (InBetween)](#52-raciocínio-em-consultas-ternárias-inbetween)
   - 5.3 [Raciocínio em Restrições Universais](#53-raciocínio-em-restrições-universais)
   - 5.4 [Considerações Finais sobre o Raciocínio](#54-considerações-finais-sobre-o-raciocínio)

## 1. Raciocínio Neuro-Simbólico (NeSy) e Logic Tensor Networks (LTN)  

### Raciocínio Neuro-Simbólico (NeSy)  
A **Inteligência Artificial Neuro-Simbólica** é uma abordagem que combina a aprendizagem profunda com o raciocínio lógico para criar sistemas mais eficientes e que superam as limitações de cada abordagem individual.  

A abordagem Neuro-Simbólica (NeSy) permite que conhecimento prévio seja incorporado ao modelo por meio de regras lógicas explícitas, garantindo que as decisões produzidas sejam interpretáveis, consistentes e semanticamente coerentes. Como o processo de aprendizado é guiado por axiomas e restrições lógicas, a dependência de grandes volumes de dados é significativamente reduzida. O resultado é um sistema que não apenas aprende padrões a partir dos dados, mas também raciocina de forma explícita, estruturada e transparente.  

Na arquitetura NeSy, há uma camada simbólica, onde são definidas as fórmulas de Lógica de Primeira Ordem e os axiomas que descrevem o domínio do problema. Essa camada simbólica é então traduzida para uma representação tensorial diferenciável, compatível com redes neurais. Durante o treinamento, o processo de backpropagation ajusta os parâmetros dos modelos neurais de modo a maximizar o grau de satisfação das fórmulas lógicas, estabelecendo um ciclo de aprendizado orientado por conhecimento estruturado e restrições semânticas.  

## Logic Tensor Networks (LTN)  
O **Logic Tensor Networks** é um framework neuro-simbólico que integra lógica de primeira ordem com aprendizado profundo, permitindo que redes neurais aprendam respeitando restrições lógicas.  

Uma LTN é composta pelos seguintes **elementos principais**:   
- **Domínio de Objetos**  
Conjunto de entidades sobre as quais o raciocínio é realizado. Neste projeto, os objetos são representados por vetores de características que descrevem posição, cor, forma e tamanho.
  
- **Constantes e Variáveis**  
Referem-se aos objetos do domínio e são usadas para instanciar as fórmulas lógicas.

- **Predicados Diferenciáveis**  
Funções que mapeiam objetos (ou pares/triplas de objetos) para valores contínuos em [0,1].    
São implementados como redes neurais, por exemplo:  
  1. Predicados de propriedades: isSquare(x), isCircle(x), isBig(x)  
  2. Predicados relacionais: leftOf(x, y), closeTo(x, y), inBetween(x, y, z)
  
- **Conectivos Lógicos Fuzzy**  
Operadores como AND (∧), OR (∨), NOT (¬) e IMPLICAÇÃO (⇒) são definidos por funções fuzzy contínuas, permitindo composição diferenciável das fórmulas.

- **Quantificadores Lógicos**
Os quantificadores permitem expressar regras globais sobre todos ou alguns objetos, por exemplo:  
  1. Universal (∀): "Para todo x, P(x) é verdadeiro"  
  2. Existencial (∃): "Existe algum x tal que P(x)"

- **Base de Conhecimento (Knowledge Base – KB)**  
Conjunto de fórmulas lógicas que codificam o conhecimento simbólico do problema, como restrições espaciais, taxonômicas e relacionais.

- **Função de Satisfação (Satisfiability)**  
Cada fórmula possui um grau de satisfação contínuo em [0,1]. O treinamento busca maximizar a satisfatibilidade agregada da base de conhecimento, ajustando os parâmetros dos predicados neurais.  

## 2. Dataset CLEVR Simplificado
Inspirado no dataset **CLEVR**, este projeto utiliza uma **versão simplificada**, focada em vetores de características, evitando o uso de imagens e reduzindo o custo computacional.  

Cada objeto do cenário é representado por um vetor de 11 dimensões, contendo atributos espaciais e semânticos:  
| Índice | Descrição |
|--------|-----------|
| 0, 1   | Posição *(x, y)* normalizada no intervalo [0, 1] |
| 2–4   | Cor (One-Hot): Vermelho, Verde, Azul |
| 5–9   | Forma (One-Hot): Círculo, Quadrado, Cilindro, Cone, Triângulo |
| 10    | Tamanho: Pequeno (0.0) ou Grande (1.0) |  

### Características do Dataset  
- Os objetos são gerados aleatoriamente a cada execução;  
- Cada cena contém 25 objetos, distribuídos em um espaço 2D;  
- As representações permitem aplicar predicados lógicos diferenciáveis, como:  
  - isSquare(x), isCircle(x), isBig(x)  
  - leftOf(x, y), rightOf(x, y), closeTo(x, y)  
  - Consultas existenciais e universais com quantificadores.

Esse formato possibilita avaliar raciocínio simbólico, satisfação lógica e generalização em múltiplos cenários aleatórios, conforme especificado no trabalho.  


## 3. Valor de Satisfação das Fórmulas Lógicas no Conjunto de Teste

Após o treinamento dos predicados neurais, as fórmulas lógicas definidas na base de conhecimento foram avaliadas no conjunto de teste utilizando Logic Tensor Networks (LTN). 
Em LTN, cada fórmula de Lógica de Primeira Ordem é associada a um grau de satisfação contínuo no intervalo [0, 1], indicando o quanto aquela fórmula é respeitada pelos dados.

### 3.1 Avaliação do Predicado *LeftOf*

O predicado relacional *leftOf(x, y)* foi treinado para capturar a relação espacial de um objeto estar à esquerda de outro a partir de suas coordenadas. Durante o treinamento,
observou-se uma redução progressiva da função de perda, indicando aprendizado adequado da relação espacial.

No conjunto de teste, a consulta lógica envolvendo o predicado *leftOf* apresentou um grau de satisfação igual a **0.6932**. Esse valor indica que a fórmula é parcialmente
satisfeita, o que é esperado em cenas sintéticas geradas aleatoriamente, onde nem todos os pares de objetos obedecem estritamente à relação espacial definida.

### 3.2 Avaliação do Predicado *InBetween*

O predicado ternário *inBetween(x, y, z)* avalia se um objeto está espacialmente entre outros dois. Por depender simultaneamente da posição relativa de três objetos, trata-se
de um predicado mais complexo do ponto de vista geométrico.

A satisfação da consulta específica envolvendo *inBetween* foi de **0.2422** no conjunto de teste, indicando baixa evidência da configuração espacial requerida. Esse resultado
é consistente com a baixa probabilidade de ocorrência dessa relação em dados gerados de forma aleatória, sem garantias estruturais de alinhamento entre os objetos.

### 3.3 Avaliação de Restrições Universais

Além das consultas existenciais, foram avaliadas restrições universais envolvendo os predicados *closeTo* e *sameSize*. Nesse caso, a fórmula lógica impõe que todos os objetos
que satisfazem determinada condição respeitem a restrição definida.

A satisfatibilidade observada para essa fórmula foi elevada, com valor médio próximo de **0.97**, indicando que a restrição universal foi amplamente satisfeita no conjunto de
teste. Esse resultado demonstra a capacidade das Logic Tensor Networks de representar e impor conhecimento simbólico global de forma eficaz.

### 3.4 Interpretação dos Resultados

Os valores de satisfatibilidade obtidos refletem diretamente a natureza das fórmulas avaliadas. Fórmulas existenciais tendem a apresentar valores intermediários, pois dependem
da existência de configurações específicas nos dados. Em contraste, restrições universais bem definidas tendem a apresentar alta satisfatibilidade quando o conhecimento simbólico
é consistente com os dados observados.


## 4. Resultados Experimentais com Múltiplas Execuções

Para avaliar a robustez do modelo e reduzir o impacto da aleatoriedade na geração dos dados, os experimentos foram repetidos cinco vezes, cada uma utilizando um dataset
sintético distinto. Em todas as execuções, foram mantidos os mesmos predicados, fórmulas lógicas e hiperparâmetros de treinamento.

### 4.1 Resultados para Consultas Existenciais (*LeftOf*)

Os resultados obtidos para as consultas existenciais envolvendo o predicado *leftOf* apresentaram variabilidade entre as execuções, refletindo a dependência dessas consultas
da distribuição espacial dos objetos nas cenas.

A satisfatibilidade média observada foi de **0.5406**, com desvio padrão de **0.0848**, indicando que a fórmula é parcialmente satisfeita na maioria dos datasets. A acurácia
média foi de **0.72**, demonstrando desempenho geral consistente.

As métricas de precisão e recall apresentaram valores baixos e alta variância. Esse comportamento ocorre devido à baixa frequência de exemplos positivos nas cenas geradas,
o que afeta diretamente consultas existenciais. Ainda assim, o modelo demonstrou capacidade de identificar corretamente os casos em que a relação está presente, como
evidenciado pelos valores máximos de F1-score obtidos em algumas execuções.

### 4.2 Resultados para Consultas Existenciais (*InBetween*)

As consultas envolvendo o predicado *inBetween* apresentaram satisfatibilidade média de **0.2873**, com baixa variação entre as execuções. A acurácia permaneceu elevada (**0.9867** em média), 
indicando que o modelo corretamente rejeitou a maioria das consultas onde a relação espacial não estava presente.

A ausência de valores positivos para precisão, recall e F1-score decorre da inexistência de exemplos positivos nos conjuntos de teste. Esse resultado é esperado em consultas
altamente específicas aplicadas a dados gerados aleatoriamente e não indica falha do modelo.

### 4.3 Resultados para Restrições Universais

As restrições universais avaliadas apresentaram comportamento consistente ao longo das cinco execuções. A satisfatibilidade média foi de **0.9631**, com baixo desvio padrão,
indicando que as fórmulas foram amplamente respeitadas independentemente do dataset utilizado.

A acurácia média foi de **0.936**, com F1-score médio de **0.9661**. O recall igual a **1.0** em todas as execuções evidencia que o modelo conseguiu satisfazer completamente as condições impostas pelas 
fórmulas universais, reforçando a eficácia da abordagem neuro-simbólica para a imposição de restrições globais.


## 5. Explicação do Raciocínio Lógico (Ponto Extra)

Além da avaliação quantitativa, o modelo permite analisar explicitamente o raciocínio utilizado para responder cada consulta lógica. Esse raciocínio é construído de forma
composicional a partir dos predicados neurais e dos conectivos lógicos fuzzy definidos na Logic Tensor Network.

### 5.1 Raciocínio em Consultas Existenciais (*LeftOf*)

Considere uma consulta do tipo:  
“Existe algum objeto que está à esquerda de outro objeto?”

Para responder a essa pergunta, o sistema avalia o predicado *leftOf(x, y)* para todos os pares de objetos da cena. Cada avaliação retorna um valor contínuo em [0,1],representando o grau em que a relação espacial é satisfeita.

Em seguida, o quantificador existencial (∃) agrega esses valores utilizando um operador fuzzy, retornando o maior grau de satisfação observado. Dessa forma, a consulta é
considerada satisfeita se existir ao menos um par de objetos que apresente evidência suficiente da relação espacial definida.

O valor de satisfação obtido reflete diretamente a melhor instância encontrada na cena, permitindo uma interpretação gradual da resposta, em vez de uma decisão estritamente booleana.

### 5.2 Raciocínio em Consultas Ternárias (*InBetween*)

No caso do predicado *inBetween(x, y, z)*, o raciocínio envolve a avaliação conjunta da posição relativa de três objetos. O sistema verifica se o objeto *y* encontra-se espacialmente entre *x* e *z*, considerando suas coordenadas.

Como essa relação exige uma configuração geométrica específica, a maioria das cenas geradas aleatoriamente não satisfaz a condição. Assim, os valores de satisfação obtidos são baixos, indicando ausência de 
evidência suficiente para confirmar a relação *inBetween*.

Esse comportamento evidencia a capacidade do modelo de rejeitar corretamente relações espaciais quando elas não estão presentes nos dados.

### 5.3 Raciocínio em Restrições Universais

Para as restrições universais, o raciocínio segue uma abordagem distinta. O quantificador universal (∀) avalia a fórmula lógica para todos os objetos que satisfazem o antecedente
da implicação.

A satisfação global é obtida pela agregação fuzzy das avaliações individuais, penalizando qualquer violação da restrição. Valores elevados de satisfatibilidade indicam que a regra
é respeitada de forma consistente em toda a cena.

Esse tipo de raciocínio demonstra a principal vantagem das Logic Tensor Networks: a capacidade de impor conhecimento simbólico global, garantindo coerência lógica mesmo em
ambientes com dados ruidosos ou incompletos.

### 5.4 Considerações Finais sobre o Raciocínio

O processo de raciocínio adotado neste trabalho permite interpretar as respostas do modelo de forma transparente. Cada valor de satisfação pode ser associado diretamente
às avaliações dos predicados e à estrutura lógica da fórmula, tornando explícito como o conhecimento aprendido é utilizado para responder às consultas.
