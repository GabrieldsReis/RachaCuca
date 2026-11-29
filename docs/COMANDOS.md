# Racha Cuca — Comandos de desenvolvimento

## 1. Compilar

Executar na raiz do projeto:

```bash
g++ -std=c++17 -Wall -Wextra codigo/src/main.cpp -o racha_cuca -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

### O que significa?

- `g++`: compilador C++
- `-std=c++17`: padrão C++17
- `-Wall -Wextra`: habilita avisos
- `codigo/src/main.cpp`: arquivo fonte
- `-o racha_cuca`: nome do executável gerado
- Os argumentos finais são as bibliotecas necessárias para a Raylib e o Linux.

---

## 2. Executar

Após compilar:

```bash
./racha_cuca
```

Digite o valor de N no terminal quando solicitado.

---

## 3. Limpar o executável

Para apagar o executável antigo:

```bash
rm -f racha_cuca
```

---

## 4. Verificar erros de whitespace no Git

```bash
git diff --check
```

---

## 5. Verificar o estado do Git

```bash
git status
```

---

## 6. Checklist de testes

### Dimensões do tabuleiro
- [ ] N = 2
- [ ] N = 3
- [ ] N = 4

### Entrada inválida
- [ ] N = 1
- [ ] N = 7

### Movimentação
- [ ] Movimento válido
- [ ] Movimento horizontal
- [ ] Movimento vertical
- [ ] Movimento inválido
- [ ] Bordas e cantos

### Imagem
- [ ] Recortes corretos
- [ ] Todas as peças presentes
- [ ] Imagem com dimensões não divisíveis perfeitamente por N

### Vitória
- [ ] Conseguir montar o tabuleiro
- [ ] Mensagem de vitória exibida

---

## 7. Observação

Sempre executar os comandos a partir da raiz do repositório para que o caminho da imagem `codigo/assets/imagem_teste.png` seja encontrado corretamente.
