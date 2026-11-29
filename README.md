# Racha Cuca

Quebra-cabeça deslizante desenvolvido em C++ com Raylib.

Projeto da disciplina **SIN216 --- Programação e Estruturas de Dados
II**, do curso de Sistemas de Informação da Universidade Federal de
Viçosa (UFV), Campus Rio Paranaíba.

## 1. Sobre o projeto

O Racha Cuca é um jogo em que o jogador precisa reorganizar as peças de
uma imagem para reconstruí-la. O programa permite criar tabuleiros de
**2 × 2 até 6 × 6**, utilizando o espaço vazio para movimentar as peças.

A imagem é dividida em regiões, e a posição inferior direita é reservada
ao espaço vazio.

## 2. Funcionalidades

-   Carregamento e divisão da imagem em peças.
-   Tabuleiros de 2 × 2 até 6 × 6.
-   Movimentação das peças por meio de cliques do mouse.
-   Verificação dos movimentos permitidos.
-   Embaralhamento do tabuleiro por movimentos válidos.
-   Armazenamento do histórico de movimentos em uma pilha.
-   Apresentação da solução passo a passo pela tecla **ESPAÇO**.
-   Verificação da conclusão do jogo.

## 3. Tecnologias e estruturas utilizadas

  -----------------------------------------------------------------------
  Tecnologia ou estrutura             Utilização
  ----------------------------------- -----------------------------------
  C++                                 Linguagem de programação.

  Raylib                              Criação da janela e exibição
                                      gráfica do jogo.

  `std::vector<int>`                  Representação do tabuleiro.

  `std::stack<Movimento>`             Armazenamento dos movimentos
                                      realizados durante o
                                      embaralhamento.

  Git e GitHub                        Versionamento e acompanhamento do
                                      desenvolvimento.
  -----------------------------------------------------------------------

O tabuleiro é representado por um vetor de inteiros. Cada posição guarda
o identificador de uma peça, enquanto `-1` representa o espaço vazio.

A pilha armazena os movimentos realizados durante o embaralhamento. Como
uma pilha segue a ordem LIFO (último a entrar, primeiro a sair), ela
permite recuperar os movimentos na ordem inversa e apresentar a solução
passo a passo.

## 4. Requisitos e instalação

Para compilar o projeto, são necessários Linux, um compilador C++ com
suporte ao C++17 e a biblioteca Raylib.

Em distribuições baseadas em Ubuntu, instale as dependências:

``` bash
sudo apt update
sudo apt install -y build-essential git libasound2-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libglu1-mesa-dev libxcursor-dev libxinerama-dev libwayland-dev libxkbcommon-dev
```

### Instalação da Raylib

O projeto foi compilado e testado com a Raylib no commit `20a738b`,
correspondente à versão de desenvolvimento 6.5.

Para obter e instalar essa versão:

``` bash
git clone https://github.com/raysan5/raylib.git
cd raylib
git checkout 20a738b
cd src
make PLATFORM=PLATFORM_DESKTOP
sudo make install
```

## 5. Compilação

Na pasta raiz do projeto, execute:

``` bash
g++ -std=c++17 -Wall -Wextra codigo/src/main.cpp -o racha_cuca -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

O comando compila o código-fonte e gera o executável `racha_cuca`.

## 6. Execução

Na pasta raiz do projeto, execute:

``` bash
./racha_cuca
```

O programa solicitará a dimensão do tabuleiro. Informe um número inteiro
entre 2 e 6.

A imagem utilizada deve estar no seguinte caminho:

``` text
codigo/assets/imagem_teste.png
```

É importante executar o programa a partir da pasta raiz para que o
caminho da imagem seja encontrado corretamente.

### Controles

  Entrada   Ação
  --------- ------------------------------------------------
  Mouse     Selecionar uma peça adjacente ao espaço vazio.
  ESPAÇO    Avançar um passo da solução.

## 7. Organização do projeto

``` text
RachaCuca/
├── codigo/
│   ├── assets/
│   │   └── imagem_teste.png
│   └── src/
│       └── main.cpp
├── versoes/
│   ├── 2026-11-21_imagem_recortes_texturas_2x2.cpp
│   ├── 2026-11-22_recorte_e_exibicao_estatica.cpp
│   ├── 2026-11-24_antes_tabuleiro_logico.cpp
│   └── 2026-11-24_identificacao_cliques_mouse.cpp
├── Relatorio_9860.pdf
├── .gitignore
└── README.md
```

-   `codigo/src/`: código-fonte principal.
-   `codigo/assets/`: imagem utilizada no jogo.
-   `versoes/`: cópias de versões anteriores do código, preservadas para
    registrar etapas do desenvolvimento.
-   `Relatorio_9860.pdf`: relatório do projeto.
-   `.gitignore`: arquivos e diretórios ignorados pelo Git.

## 8. Relatório do projeto

O [relatório completo](Relatorio_9860.pdf) está disponível na raiz do
repositório. O documento apresenta a descrição do desenvolvimento, as
estruturas de dados utilizadas, as decisões de implementação e os testes
realizados.

O histórico de desenvolvimento também pode ser consultado pelos commits
do repositório no GitHub.
