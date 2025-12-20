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
