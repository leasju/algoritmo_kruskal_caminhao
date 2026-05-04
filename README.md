# Kruskal - Transporte entre Ilhas com Restrição de Peso

## 📌 Descrição

Este projeto foi desenvolvido como parte da disciplina **Grafos e Redes Sociais**, ministrada pelo professor **Fernando Soares de Aguiar Neto**, na **PUC-Campinas**.

O objetivo é resolver um problema de grafos que consiste em determinar o **peso máximo que um caminhão pode transportar entre duas ilhas**, respeitando os limites de peso das pontes disponíveis.

---

## 🧠 Ideia do Problema

Dado um conjunto de:

* **Ilhas (vértices)**
* **Pontes (arestas com peso)**
* **Consultas (pares de origem e destino)**

Para cada consulta, deseja-se:

> Encontrar um caminho entre duas ilhas onde o **menor peso das pontes seja o maior possível**.

Esse tipo de problema é conhecido como:

📍 **Maximum Bottleneck Path (Caminho de Gargalo Máximo)**

---

## ⚙️ Abordagem Utilizada

A solução implementada utiliza uma adaptação do algoritmo de **Kruskal**, combinada com a estrutura de dados **Union-Find**.

### Etapas do algoritmo:

1. Ordenar as pontes em ordem decrescente de peso
2. Para cada consulta:

   * Inicializar as ilhas como conjuntos independentes
   * Conectar ilhas a partir das pontes com maior capacidade
   * Interromper quando origem e destino estiverem conectados
3. O peso da última ponte utilizada representa o limite máximo suportado

---

## 📂 Formato da Entrada

O arquivo de entrada (`.txt`) segue o seguinte padrão:

```txt
I P S
A B P
...
X Y
```

### Onde:

| Símbolo | Significado                        |
| ------- | ---------------------------------- |
| I       | número de ilhas                    |
| P       | número de pontes                   |
| S       | número de consultas                |
| A B P   | ponte entre ilhas A e B com peso P |
| X Y     | consulta entre ilha X e Y          |

---

## 🧪 Exemplo de Entrada

```txt
4 5 4
1 2 9
1 3 0
2 3 8
2 4 7
3 4 4
1 4
2 1
3 1
4 3
```

---

## 📊 Saída Esperada

```txt
7
9
8
7
```

---

## 🛠️ Tecnologias Utilizadas

* Python
* NetworkX (modelagem de grafos)
* Matplotlib (visualização opcional)
* Git e GitHub

---

## 📁 Estrutura do Projeto

```
📦 projeto-grafos
 ┣ 📜 main.py
 ┣ 📜 txt1.txt
 ┗ 📜 README.md
```

---

## ▶️ Como Executar

### 1. Clonar o repositório

```bash
git clone https://github.com/seu-user/seu-repo.git
```

### 2. Executar o código

```python
linhas = ler_arquivo("txt1.txt")
```

---

## 📌 Observações

* As ilhas são numeradas a partir de **1**
* Cada consulta é tratada individualmente
* O algoritmo prioriza sempre as pontes de maior capacidade

---

## 📚 Referências

* Algoritmo de Kruskal
* Estrutura Union-Find
* Fundamentos de Teoria dos Grafos


