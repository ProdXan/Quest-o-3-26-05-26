# Quest-o-3-26-05-26
Questão 3 26/05/26

1. O que é uma árvore em estrutura de dados?
Diferente de pilhas e filas, onde os dados ficam em sequência (um atrás do outro), uma árvore organiza os dados de forma hierárquica. Pense no sistema de pastas do seu computador: você tem uma pasta principal, dentro dela tem subpastas, e dentro delas, arquivos. Visualmente, ela parece uma árvore da natureza, só que desenhada de cabeça para baixo na computação: a base fica no topo e ela vai se ramificando para baixo.

2. O que é o nó raiz? Exemplo:
O nó raiz é o ponto de partida da árvore, o topo absoluto. É o único nó que não tem nenhum "pai" acima dele.

Exemplo: No sistema de arquivos do Linux ou Mac, a raiz é a pasta /. No Windows, é o C:\. Toda a estrutura do sistema nasce a partir dali.

3. O que são nós filhos?
São os nós que estão conectados logo abaixo de um nó anterior (que é chamado de nó pai). Um nó pai pode ter vários filhos.

4. O que é um nó folha?
São os nós que ficam nas extremidades finais da árvore. Eles não possuem nenhum filho abaixo deles. No sistema de pastas, os nós folhas seriam os arquivos finais (como um documento .txt ou uma imagem .png).

5. Qual é a diferença entre uma árvore e uma lista?
Lista: É linear. Cada elemento tem apenas um sucessor e um antecessor. É boa para dados sequenciais (como uma lista de compras).

Árvore: É não-linear e hierárquica. Um elemento pode se ramificar em múltiplos caminhos abaixo dele. É perfeita para representar relações de subordinação ou tomadas de decisão.

Árvores com Dicionários em Python (Exercícios 6 ao 8)
Uma forma bem visual de entender árvores sem criar classes complexas ainda é usando dicionários aninhados.

6 e 7. Árvore simples com Raiz e dois Filhos
Python
# Criando a estrutura
arvore_simples = {
    'valor': 'Raiz',
    'filhos': [
        {'valor': 'Filho Esquerdo', 'filhos': []},
        {'valor': 'Filho Direito', 'filhos': []}
    ]
}

# Exibindo os valores
print("Nó Raiz:", arvore_simples['valor'])
print("Primeiro Filho:", arvore_simples['filhos']['valor'])
print("Segundo Filho:", arvore_simples['filhos']['valor'])
8. Árvore representando uma Família (Avô, Filhos e Netos)
Python
familia = {
    'nome': 'Avô Carlos',
    'filhos': [
        {
            'nome': 'Tio Bruno',
            'filhos': [] # Não tem filhos
        },
        {
            'nome': 'Mãe Ana',
            'filhos': [
                {'nome': 'Neto Daniel', 'filhos': []},
                {'nome': 'Neta Elisa', 'filhos': []}
            ]
        }
    ]
}

# Print rápido para ver a estrutura hierárquica
print(f"Patriarca: {familia['nome']}")
print(f"  Filho 1: {familia['filhos']['nome']}")
print(f"  Filho 2: {familia['filhos']['nome']}")
print(f"    Neto 1 de Ana: {familia['filhos']['filhos']['nome']}")
print(f"    Neto 2 de Ana: {familia['filhos']['filhos']['nome']}")
Árvores Binárias com Classes (Exercícios 9 ao 13)
9. O que é uma árvore binária?
É um tipo especial de árvore onde cada nó pode ter, no máximo, dois filhos (geralmente chamados de filho da esquerda e filho da direita). Ninguém ali pode ter 3 ou mais ramificações diretas.

10, 11, 12 e 13. Criando a Classe Nó e testando a Árvore Binária
Python
# 11. Classe Nó com valor, esquerda e direita
class No:
    def __init__(self, valor):
        self.valor = valor
        self.esquerda = None  # Aponta para o filho esquerdo
        self.direita = None   # Aponta para o filho direito

# 12. Inserindo valores manualmente
raiz = No(10)               # Raiz da árvore
raiz.esquerda = No(20)      # Filho esquerdo da raiz
raiz.direita = No(30)       # Filho direito da raiz

# Adicionando netos para deixar mais interessante
raiz.esquerda.esquerda = No(40)

# Exibindo os resultados requisitados
print("Valor da Raiz:", raiz.valor) # Exercício 12
print("Filho Esquerdo da Raiz:", raiz.esquerda.valor) # Exercício 13
print("Filho Direito da Raiz:", raiz.direita.valor)   # Exercício 13
Percursos em Árvores (Exercícios 14 ao 17)
14. O que significa percorrer uma árvore?
Significa visitar todos os nós da árvore exatamente uma vez para processar ou exibir seus dados. Como a árvore não é uma linha reta, existem ordens (estratégias) diferentes para fazer essa visitação.

15. Pré-Ordem (Pre-order)
Você visita primeiro a Raiz, depois percorre toda a subárvore da Esquerda e, por fim, a da Direita.

Regra de bolso: Raiz -> Esquerda -> Direita.

16. Em Ordem (In-order)
Você percorre primeiro a subárvore da Esquerda, visita a Raiz, e depois percorre a Direita. Em árvores binárias de busca, esse percurso lê os números na ordem crescente perfeitamente.

Regra de bolso: Esquerda -> Raiz -> Direita.

17. Pós-Ordem (Post-order)
Você percorre a subárvore da Esquerda primeiro, depois a da Direita, e por último visita a Raiz. Muito usada para deletar árvores ou calcular o tamanho de pastas (já que você precisa saber o tamanho dos arquivos antes de somar na pasta pai).

Regra de bolso: Esquerda -> Direita -> Raiz.

Funções Avançadas e Algoritmos (Exercícios 18 e 19)
Aqui usamos recursão (funções que chamam a si mesmas), que é o padrão ouro para trabalhar com árvores.

Python
# Reutilizando a classe No criada anteriormente
class No:
    def __init__(self, valor):
        self.valor = valor
        self.esquerda = None
        self.direita = None

# 18. Função para contar os nós
def contar_nos(raiz):
    if raiz is None:
        return 0
    # O total de nós é: 1 (o nó atual) + os nós da esquerda + os nós da direita
    return 1 + contar_nos(raiz.esquerda) + contar_nos(raiz.direita)

# 19. Função para calcular a altura da árvore
def calcular_altura(raiz):
    if raiz is None:
        return -1  # Árvore vazia tem altura -1 (ou 0 dependendo da convenção, -1 é comum para contar arestas)
    
    altura_esq = calcular_altura(raiz.esquerda)
    altura_dir = calcular_altura(raiz.direita)
    
    # A altura atual é 1 + a maior altura entre os dois lados
    return 1 + max(altura_esq, altura_dir)

# --- Testando as funções ---
# Montando a árvore:
#       50
#      /  \
#    30    70
#   /
#  20

teste_raiz = No(50)
teste_raiz.esquerda = No(30)
teste_raiz.direita = No(70)
teste_raiz.esquerda.esquerda = No(20)

print("Total de nós na árvore:", contar_nos(teste_raiz))   # Deve exibir 4
print("Altura da árvore:", calcular_altura(teste_raiz))     # Deve exibir 2 (distância da raiz até a folha mais profunda)
Aplicação no Mundo Real (Exercício 20)
Onde isso se aplica? Organogramas de Empresas ou Menus de Categorias
No mundo real, árvores são muito usadas para gerenciar Sistemas de E-commerce (Categorias de Produtos). Por exemplo: Uma categoria "Eletrônicos" tem as subcategorias "Celulares" e "Computadores". "Celulares" se divide em "Android" e "iOS".

Aqui está um exemplo em Python simulando uma navegação de categorias de produtos usando nossa classe No:

Python
class Categoria:
    def __init__(self, nome):
        self.nome = nome
        self.subcategorias = [] # Usando lista para permitir múltiplos filhos

    def adicionar_subcategoria(self, sub):
        self.subcategories = self.subcategorias.append(sub)

# Criando a árvore do e-commerce
raiz_loja = Categoria("Departamento Geral")

cat_eletronicos = Categoria("Eletrônicos")
cat_vestuario = Categoria("Vestuário")

# Pendurando na raiz
raiz_loja.subcategorias.append(cat_eletronicos)
raiz_loja.subcategorias.append(cat_vestuario)

# Adicionando subcategorias aos Eletrônicos
cat_eletronicos.subcategorias.append(Categoria("Smartphones"))
cat_eletronicos.subcategorias.append(Categoria("Notebooks"))

# Função simples para exibir o catálogo completo de forma hierárquica
def exibir_catalogo(no, nivel=0):
    print("  " * nivel + f"- {no.nome}")
    for sub in no.subcategorias:
        exibir_catalogo(sub, nivel + 1)

print("=== MENU DE CATEGORIAS DO E-COMMERCE ===")
exibir_catalogo(raiz_loja)
