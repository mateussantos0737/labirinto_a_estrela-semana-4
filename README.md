# Sistema Inteligente de Navegação em Labirintos usando A*

## 1. Sobre o projeto

Este projeto consiste no desenvolvimento de um sistema inteligente capaz de encontrar caminhos em labirintos utilizando o algoritmo de busca A* (A-Star).

O labirinto é representado por uma grade, na qual algumas posições são livres e outras são ocupadas por paredes. O objetivo é encontrar um caminho válido entre uma posição inicial e uma posição de destino, evitando os obstáculos.

O projeto foi desenvolvido em Python como atividade da disciplina de Inteligência Artificial.

## 2. Objetivos

- Representar um labirinto por meio de uma grade.
- Identificar posições iniciais, objetivos e obstáculos.
- Implementar o algoritmo de busca A*.
- Utilizar a heurística de Manhattan para orientar a busca.
- Encontrar um caminho válido até o objetivo.
- Informar quando não existe caminho possível.
- Testar o funcionamento do sistema em diferentes situações.

## 3. Tecnologias utilizadas

- **Python 3:** linguagem de programação utilizada.
- **Heapq:** biblioteca utilizada para organizar a fila de prioridade da busca A*.
- **Unittest:** biblioteca utilizada para realizar os testes automatizados.
- **Git e GitHub:** utilizados para versionamento e armazenamento do projeto.

## 4. Como funciona o algoritmo A*

O algoritmo A* é um método de busca que utiliza o custo do caminho percorrido e uma estimativa da distância até o objetivo para decidir qual posição explorar primeiro.

A função utilizada é:

\[
f(n) = g(n) + h(n)
\]

- **g(n):** custo do caminho percorrido desde o início até a posição atual.
- **h(n):** estimativa da distância entre a posição atual e o objetivo.
- **f(n):** valor utilizado para determinar a prioridade de exploração.

Neste projeto, foi utilizada a **heurística de Manhattan**, que calcula a distância entre duas posições considerando movimentos horizontais e verticais.

## 5. Representação do labirinto

O labirinto é representado por uma matriz:

- `0`: posição livre.
- `1`: parede ou obstáculo.

Na visualização do terminal, os símbolos representam:

- `S`: posição inicial.
- `G`: objetivo.
- `#`: parede.
- `*`: caminho encontrado.
- `.`: posição livre.

## 6. Estrutura do projeto

```text
Projeto_AStar_Semana4/
├── imagens/
│   ├── execucao-caminho-encontrado.png
│   ├── execucao-sem-caminho.png
│   └── testes-14-aprovados.png
├── src/
│   ├── __init__.py
│   ├── __main__.py
│   ├── labirinto.py
│   ├── no.py
│   ├── busca_astar.py
│   └── visualizador.py
├── tests/
│   ├── test_labirinto.py
│   ├── test_no.py
│   └── test_busca_astar.py
└── README.md
```

**Responsabilidade dos arquivos:**

- `labirinto.py`: representa o labirinto e controla as posições válidas e os vizinhos.
- `no.py`: representa os nós utilizados durante a busca.
- `busca_astar.py`: implementa o algoritmo A*.
- `visualizador.py`: apresenta o labirinto e o caminho encontrado no terminal.
- `__main__.py`: executa o programa.
- `tests/`: contém os testes automatizados.

## 7. Instalação e execução

### Requisitos

- Python 3 instalado.
- Projeto disponível no computador.

### Executando o programa

Abra o CMD ou PowerShell na pasta principal do projeto e execute:

```bash
python -m src
```

O programa apresentará o labirinto no terminal, destacando a posição inicial, o objetivo, as paredes e o caminho encontrado.

### Exemplo: caminho encontrado

A imagem abaixo mostra uma execução em que o algoritmo encontrou uma rota até o objetivo.

![Execução com caminho encontrado](imagens/execucao-caminho-encontrado.png)

## 8. Testes automatizados

O projeto utiliza a biblioteca `unittest` para verificar o funcionamento das classes e do algoritmo.

Para executar os testes, utilize:

```bash
python -m unittest discover -s tests
```

Entre os cenários testados estão:

- Cálculo da heurística de Manhattan.
- Encontrar um caminho válido sem atravessar paredes.
- Início igual ao objetivo.
- Situação em que não existe caminho.
- Objetivo localizado em uma parede.
- Posição inicial localizada em uma parede.
- Verificação de caminho mais curto.
- Execução em um labirinto de 10x10.

**Resultado:** foram executados 14 testes, todos aprovados.

![Resultado dos 14 testes aprovados](imagens/testes-14-aprovados.png)

## 9. Resultados obtidos

O sistema consegue encontrar caminhos válidos entre a posição inicial e o objetivo, respeitando os obstáculos presentes no labirinto.

Quando existe uma rota disponível, o programa apresenta o caminho encontrado e a quantidade de passos necessários. Quando não existe uma rota possível, o sistema informa que não foi possível alcançar o objetivo.

### Exemplo: caminho não encontrado

A imagem abaixo mostra uma situação em que uma parede bloqueia a passagem e o algoritmo informa que não existe caminho até o objetivo.

![Execução sem caminho disponível](imagens/execucao-sem-caminho.png)

## 10. Limitações do projeto

O sistema possui algumas limitações:

- Trabalha com labirintos representados por grades.
- Permite apenas movimentos horizontais e verticais.
- Não possui movimentação diagonal.
- Não utiliza aprendizado de máquina.
- Não gera labirintos automaticamente.
- Não trabalha com múltiplos agentes.

## 11. Conclusão

O desenvolvimento do projeto permitiu aplicar conceitos de Inteligência Artificial por meio do algoritmo de busca A*.

Foi possível construir uma representação de labirintos, implementar uma estratégia de busca heurística e testar o funcionamento do sistema em diferentes situações.

O projeto demonstra como algoritmos de busca podem ser utilizados para resolver problemas de navegação e encontrar caminhos evitando obstáculos.
