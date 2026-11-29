# Racha Cuca

Quebra-cabeça deslizante desenvolvido em C++ utilizando a biblioteca Raylib.

Projeto da disciplina **SIN216 — Programação e Estruturas de Dados II**, do curso de Sistemas de Informação da Universidade Federal de Viçosa (UFV), Campus Rio Paranaíba.

## 1. Sobre o projeto

O Racha Cuca é um jogo em que uma imagem é dividida em várias peças, organizadas em um tabuleiro. O jogador deve movimentar as peças pelo espaço vazio até conseguir reconstruir a imagem.

É possível escolher o tamanho do tabuleiro, de 2 × 2 até 6 × 6. A posição inferior direita fica vazia e é utilizada para movimentar as demais peças.

## 2. Funcionalidades

O programa possui as seguintes funcionalidades:

- Carregamento de uma imagem e divisão em peças.
- Escolha do tamanho do tabuleiro, de 2 a 6.
- Ajuste dos recortes para imagens cujas dimensões não são divisíveis igualmente por N.
- Exibição das peças em uma janela gráfica.
- Movimentação das peças utilizando o mouse.
- Verificação se a peça selecionada está ao lado do espaço vazio.
- Embaralhamento do tabuleiro por movimentos válidos.
- Armazenamento dos movimentos realizados durante o embaralhamento.
- Exibição da solução passo a passo ao pressionar a tecla **ESPAÇO**.
- Identificação de quando o jogador termina o quebra-cabeça.
- Liberação das texturas e encerramento da janela.

## 3. Tecnologias e estruturas utilizadas

- **C++17:** linguagem utilizada no desenvolvimento.
- **Raylib:** biblioteca utilizada para carregar a imagem e criar a interface gráfica.
- **`std::vector<int>`:** utilizado para representar as posições das peças no tabuleiro. O valor `-1` indica o espaço vazio.
- **`std::stack<Movimento>`:** utilizada para guardar os movimentos do embaralhamento e recuperá-los na ordem inversa.
- **Git e GitHub:** utilizados para versionar o projeto.

## 4. Requisitos

Para compilar o projeto, é necessário ter:

- Linux.
- Compilador C++ com suporte ao C++17.
- GNU Make.
- Raylib.
- Bibliotecas necessárias para a execução gráfica.

O executável incluído no projeto foi compilado para Linux x86-64. A Raylib está incorporada ao executável, mas ainda são necessárias algumas bibliotecas do sistema para executá-lo.

## 5. Instalação

Em distribuições baseadas em Ubuntu, instale as dependências com:

```bash
sudo apt update
sudo apt install -y build-essential git libasound2-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libglu1-mesa-dev libxcursor-dev libxinerama-dev libwayland-dev libxkbcommon-dev
```

### Instalação da Raylib

Caso a Raylib não esteja disponível nos repositórios do sistema, é possível compilá-la a partir do código-fonte:

```bash
git clone https://github.com/raysan5/raylib.git
cd raylib
git checkout 20a738b
cd src
make PLATFORM=PLATFORM_DESKTOP
sudo make install
```

O projeto foi compilado utilizando o commit `20a738b` da Raylib, versão de desenvolvimento 6.5.

## 6. Compilação

Na pasta principal do projeto, execute:

```bash
g++ -std=c++17 -Wall -Wextra codigo/src/main.cpp -o racha_cuca -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

Após a compilação, será criado o executável `racha_cuca`.

## 7. Como executar

Na pasta principal do projeto, execute:

```bash
./racha_cuca
```

O programa solicitará o tamanho do tabuleiro. Informe um número entre 2 e 6.

A imagem utilizada pelo jogo deve estar no seguinte caminho:

```text
codigo/assets/imagem_teste.png
```

É importante executar o programa a partir da pasta principal do projeto, pois o caminho da imagem é relativo a ela.

### Controles

| Entrada | Ação |
|---|---|
| Mouse | Selecionar e movimentar uma peça, desde que esteja ao lado do espaço vazio. |
| ESPAÇO | Mostrar o próximo movimento da solução. |

## 8. Organização dos arquivos

```text
RachaCuca/
├── .vscode/
│   └── tasks.json
├── codigo/
│   ├── assets/
│   │   └── imagem_teste.png
│   └── src/
│       └── main.cpp
├── docs/
│   ├── testes/
│   └── COMANDOS.md
├── versoes/
│   ├── 2026-11-21_imagem_recortes_texturas_2x2.cpp
│   ├── 2026-11-22_recorte_e_exibicao_estatica.cpp
│   ├── 2026-11-24_antes_tabuleiro_logico.cpp
│   └── 2026-11-24_identificacao_cliques_mouse.cpp
├── .gitignore
├── racha_cuca
└── README.md
```

- `codigo/src/`: código principal do jogo.
- `codigo/assets/`: imagem utilizada no quebra-cabeça.
- `docs/`: arquivos de documentação e testes.
- `versoes/`: versões anteriores do código, guardadas durante o desenvolvimento.
- `.vscode/`: configurações utilizadas no VS Code.
- `racha_cuca`: executável do jogo.

## 9. Testes

Foram testados o carregamento e o recorte da imagem, diferentes tamanhos de tabuleiro, a movimentação das peças, o embaralhamento e a apresentação da solução.

Também foram verificadas entradas inválidas, imagens cujas dimensões não são divisíveis igualmente pelo tamanho do tabuleiro e o encerramento do programa com a liberação das texturas.

## 10. Observações

O projeto inclui o código-fonte e um executável para Linux x86-64.

Caso o executável não funcione em outro ambiente, pode ser necessário instalar as bibliotecas do sistema ou compilar o projeto novamente seguindo as instruções acima.

A imagem `imagem_teste.png` também deve ser mantida no caminho indicado para que o programa consiga carregá-la.