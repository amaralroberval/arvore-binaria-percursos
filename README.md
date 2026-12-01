Árvore Binária em Python
Implementação de uma árvore binária com os três percursos clássicos (pré-ordem, em-ordem e pós-ordem) e o cálculo da altura (em arestas).
Estrutura do projeto
```
arvore-binaria/
├── arvore.py        # implementação (No, percursos, altura, montar_arvore)
├── test_arvore.py   # testes automatizados
└── README.md
```
Requisitos
Python 3.8 ou superior (não precisa instalar nenhuma biblioteca extra)
Confira a versão com:
```bash
python --version
```
> Em Linux/macOS, pode ser necessário usar `python3` no lugar de `python`.
Como executar o programa
Dentro da pasta do projeto:
```bash
python arvore.py
```
Saída esperada:
```
Pré-ordem: A, B, C, D, E, G, I, F, H, J
Em-ordem:  A, B, I, G, E, D, F, J, H, C
Pós-ordem: I, G, E, J, H, F, D, C, B, A
Altura (arestas): 6
```
> **Importante:** o último `print` do `arvore.py` precisa ficar **indentado** dentro do bloco `if __name__ == "__main__":`. Sem isso, o arquivo dá `NameError` ao ser importado (e os testes falham).
Como executar os testes
Os testes usam o módulo `unittest`, que já vem com o Python.
```bash
python -m unittest -v
```
Ou, rodando só o arquivo de testes:
```bash
python test_arvore.py
```
Saída esperada (resumida):
```
test_altura ... ok
test_em_ordem ... ok
test_pos_ordem ... ok
test_pre_ordem ... ok
test_arvore_vazia ... ok
test_no_unico ... ok

Ran 6 tests in 0.001s
OK
```
Se você usa `pytest`, também funciona:
```bash
pip install pytest
pytest -v
```
O que os testes verificam
Teste	O que valida
`test_pre_ordem`	Ordem Raiz → Esquerda → Direita da árvore de exemplo
`test_em_ordem`	Ordem Esquerda → Raiz → Direita
`test_pos_ordem`	Ordem Esquerda → Direita → Raiz
`test_altura`	Altura 6 (em arestas)
`test_arvore_vazia`	Percursos retornam `[]` e altura retorna `-1` para `None`
`test_no_unico`	Árvore com um só nó tem altura `0`
A árvore de exemplo
A função `montar_arvore()` constrói esta árvore e devolve o nó raiz (`A`):
```
A
 \
  B
   \
    C
   /
  D
 / \
E   F
/    \
G     H
/     /
I    J
```
Relações usadas no código:
`A.direita = B`, `B.direita = C`, `C.esquerda = D`
`D.esquerda = E`, `D.direita = F`
`E.esquerda = G`, `G.esquerda = I`
`F.direita = H`, `H.esquerda = J`
Como usar cada estrutura e função
`No` — nó da árvore
Cada nó guarda um `valor` e referências para os filhos `esquerda` e `direita` (ambos começam como `None`).
```python
from arvore import No

raiz = No("X")
raiz.esquerda = No("Y")
raiz.direita = No("Z")
```
`pre_ordem(no)` — Raiz, Esquerda, Direita
Retorna uma lista com os valores na ordem visitada.
```python
from arvore import No, pre_ordem

raiz = No("X")
raiz.esquerda = No("Y")
raiz.direita = No("Z")

print(pre_ordem(raiz))  # ['X', 'Y', 'Z']
```
`em_ordem(no)` — Esquerda, Raiz, Direita
```python
from arvore import em_ordem

print(em_ordem(raiz))  # ['Y', 'X', 'Z']
```
`pos_ordem(no)` — Esquerda, Direita, Raiz
```python
from arvore import pos_ordem

print(pos_ordem(raiz))  # ['Y', 'Z', 'X']
```
`altura_arestas(no)` — altura contada em arestas
Árvore vazia (`None`) → `-1`
Um único nó → `0`
Caso geral → `1 + max(altura da esquerda, altura da direita)`
```python
from arvore import altura_arestas

print(altura_arestas(None))  # -1
print(altura_arestas(raiz))  # 1
```
`montar_arvore()` — árvore de exemplo pronta
```python
from arvore import montar_arvore, pre_ordem, em_ordem, pos_ordem, altura_arestas

raiz = montar_arvore()

print("Pré-ordem:", ", ".join(pre_ordem(raiz)))
print("Em-ordem: ", ", ".join(em_ordem(raiz)))
print("Pós-ordem:", ", ".join(pos_ordem(raiz)))
print("Altura (arestas):", altura_arestas(raiz))
```
Exemplo completo: montando sua própria árvore
Crie um arquivo `demo.py` na mesma pasta:
```python
from arvore import No, pre_ordem, em_ordem, pos_ordem, altura_arestas


def main():
    #       1
    #      / \
    #     2   3
    #    /
    #   4
    raiz = No(1)
    raiz.esquerda = No(2)
    raiz.direita = No(3)
    raiz.esquerda.esquerda = No(4)

    # Os percursos retornam listas; para usar ", ".join é preciso converter para str
    print("Pré-ordem:", pre_ordem(raiz))       # [1, 2, 4, 3]
    print("Em-ordem: ", em_ordem(raiz))        # [4, 2, 1, 3]
    print("Pós-ordem:", pos_ordem(raiz))       # [4, 2, 3, 1]
    print("Altura (arestas):", altura_arestas(raiz))  # 2


if __name__ == "__main__":
    main()
```
Execute com:
```bash
python demo.py
```
> **Atenção:** `", ".join(...)` só funciona com listas de **strings** (como `"A"`, `"B"`). Com números, imprima a lista direto ou use `", ".join(map(str, lista))`.
Versionamento com Git
```bash
git init
git add .
git commit -m "Adiciona árvore binária, testes e README"
```
Recomenda-se criar um `.gitignore` com o conteúdo:
```
__pycache__/
*.pyc
```