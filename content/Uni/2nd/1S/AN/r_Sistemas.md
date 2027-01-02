# Blocos 1 e 2

---

# Bloco 1: Sistemas triangulares

## 1.1 Fundamento e intuição

Queremos resolver $Ax = b$, com $A$ de ordem $n$, $b$ conhecido e $x$ desconhecido. Vamos assumir que há **solução única**.

Num sistema geral, todas as equações misturam todas as incógnitas: para saber $x_1$ precisas de $x_2$, para saber $x_2$ precisas de $x_1$, e assim por diante. É um nó.

Num **sistema triangular** não há nó. Há uma equação com **uma só incógnita**, outra que acrescenta **apenas uma nova**, e assim sucessivamente. É como uma fila de dominós: resolves a primeira e cada resultado desbloqueia o seguinte.

```
Triangular INFERIOR (L)          Triangular SUPERIOR (U)

 ■ · · ·   ← começa aqui          ■ ■ ■ ■
 ■ ■ · ·       ↓                  · ■ ■ ■       ↑
 ■ ■ ■ ·       ↓                  · · ■ ■       ↑
 ■ ■ ■ ■       ↓                  · · · ■   ← começa aqui

 Substituição DIRETA              Substituição INVERSA
 (de cima para baixo)             (de baixo para cima)
```

($■$ pode ser não nulo; $·$ é zero.)

**Padrão a reconhecer:** começa-se sempre pela linha que tem **um único** elemento não nulo.

Isto é importante porque quase todo o capítulo consiste em **transformar um problema difícil em sistemas triangulares**.

**Quando há solução única?** O determinante de uma matriz triangular é o produto da diagonal:

$$\det(T) = t_{11}\,t_{22}\cdots t_{nn}$$

Logo, há solução única se e só se **todos os elementos da diagonal são não nulos**. Faz sentido: são exatamente os números pelos quais vais dividir.

## 1.2 Fórmulas e algoritmos

### Substituição direta ($Lx = b$)

$$x_1 = \frac{b_1}{\ell_{11}}, \qquad x_i = \frac{b_i - \displaystyle\sum_{j=1}^{i-1}\ell_{ij}x_j}{\ell_{ii}}, \quad i = 2,\dots,n$$

- $b_i$: termo independente da linha $i$
- $\ell_{ij}x_j$, com $j<i$: contribuição das incógnitas **já conhecidas**
- $\ell_{ii}$: coeficiente da **única incógnita nova**

Em palavras: **(lado direito − o que já sei) ÷ coeficiente do que quero saber**.

### Substituição inversa ($Ux = b$)

$$x_n = \frac{b_n}{u_{nn}}, \qquad x_i = \frac{b_i - \displaystyle\sum_{j=i+1}^{n}u_{ij}x_j}{u_{ii}}, \quad i = n-1,\dots,1$$

A ideia é a mesma. Só muda o sentido, e as incógnitas conhecidas estão agora **à direita** da diagonal ($j>i$).

### Em MATLAB

```matlab
function x = subDireta(L, b)
  n = length(b);
  x = zeros(n,1);                 % garante vetor coluna
  x(1) = b(1)/L(1,1);
  for i = 2:n
    x(i) = (b(i) - L(i,1:i-1)*x(1:i-1)) / L(i,i);
  end
end

function x = subInversa(U, b)
  n = length(b);
  x = zeros(n,1);
  x(n) = b(n)/U(n,n);
  for i = n-1:-1:1
    x(i) = (b(i) - U(i,i+1:n)*x(i+1:n)) / U(i,i);
  end
end
```

A expressão `L(i,1:i-1)*x(1:i-1)` é **linha vezes coluna**, ou seja, o somatório todo de uma vez.

### Quantas operações?

Na linha $i$ fazes:

- $i-1$ multiplicações e $1$ divisão, ou seja, $i$ multiplicações/divisões
- $i-1$ adições/subtrações

Somando todas as linhas:

$$\underbrace{\sum_{i=1}^{n} i = \frac{n^2+n}{2}}_{\times,\ \div} \qquad \underbrace{\sum_{i=1}^{n}(i-1) = \frac{n^2-n}{2}}_{+,\ -} \qquad \Rightarrow \quad \text{total} = n^2$$

**Visualização:** fazes trabalho proporcional ao número de posições do triângulo, que é cerca de metade de um quadrado $n\times n$, com duas operações por posição. Se $n$ duplica, o custo fica cerca de **4 vezes** maior. A substituição inversa custa o mesmo.

### Erros comuns

- Usar substituição direta numa matriz superior, ou o contrário. Olha primeiro para onde estão os zeros.
- Esquecer a divisão por $\ell_{ii}$ ou $u_{ii}$, sobretudo quando a diagonal não é toda $1$.
- Trocar o sinal ao passar termos para o outro lado quando há coeficientes negativos.
- Em MATLAB, misturar vetores linha e coluna. Usa `b = [1;2;3]` ou `b = [1 2 3]'`.
- Na substituição inversa, esquecer o passo `-1` em `n-1:-1:1` (o ciclo não executa).

## 1.3 Exemplos trabalhados

### Substituição direta

$$\begin{cases} 2x_1 = 4 \\ 3x_1 - x_2 = 5 \\ x_1 + 2x_2 + 4x_3 = 12 \end{cases}$$

1. $x_1 = 4/2 = 2$
2. $x_2 = (5 - 3\cdot 2)/(-1) = (-1)/(-1) = 1$
3. $x_3 = (12 - 1\cdot 2 - 2\cdot 1)/4 = 8/4 = 2$

Solução: $x = (2, 1, 2)^T$.

### Substituição inversa

$$\begin{cases} 2x_1 + x_2 - x_3 = 5 \\ \phantom{2x_1 + {}} 3x_2 + 2x_3 = 4 \\ \phantom{2x_1 + 3x_2 + {}} 4x_3 = -4 \end{cases}$$

1. $x_3 = -4/4 = -1$
2. $x_2 = (4 - 2\cdot(-1))/3 = 2$
3. $x_1 = (5 - 1\cdot 2 - (-1)\cdot(-1))/2 = 2/2 = 1$

Solução: $x = (1, 2, -1)^T$.

**Confirma sempre** numa equação que use todas as incógnitas: $2(1) + 2 - (-1) = 5$ ✓

## 1.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`: **Exercício 1** e **Exercício 2**.

---

# Bloco 2: Método de eliminação de Gauss

## 2.1 Fundamento e intuição

Já sabes resolver sistemas triangulares. A pergunta natural é: **como transformar um sistema qualquer num triangular sem mudar a solução?**

Há três operações permitidas sobre as linhas:

1. Trocar duas linhas
2. Multiplicar uma linha por um escalar **não nulo**
3. Somar a uma linha um múltiplo de outra

**Porque não mudam a solução?** Pensa numa balança equilibrada. Cada equação é uma balança. Se somas a uma balança equilibrada um múltiplo de outra também equilibrada, continua equilibrada. Além disso, cada operação é **reversível** (se somaste $3L_1$, podes subtrair $3L_1$), por isso não se ganham nem se perdem soluções.

O método tem duas fases:

$$(A\,|\,b) \xrightarrow{\ \text{eliminação}\ } (U\,|\,\beta) \xrightarrow{\ \text{substituição inversa}\ } x$$

A eliminação cria zeros **coluna a coluna**, da esquerda para a direita, formando uma escada:

```
 início          passo 1         passo 2         passo 3

 P ■ ■ ■         ■ ■ ■ ■         ■ ■ ■ ■         ■ ■ ■ ■
 ■ ■ ■ ■         0 P ■ ■         0 ■ ■ ■         0 ■ ■ ■
 ■ ■ ■ ■   →     0 ■ ■ ■   →     0 0 P ■   →     0 0 ■ ■
 ■ ■ ■ ■         0 ■ ■ ■         0 0 ■ ■         0 0 0 ■
```

($P$ é o pivô que vai ser usado no passo seguinte.)

**Padrão a reconhecer:** depois do passo 1 sobra um sistema mais pequeno, $(n-1)\times(n-1)$, no canto inferior direito. O passo 2 faz **exatamente o mesmo** a esse bloco. Se sabes fazer um passo, sabes fazer todos.

**Porquê esta ordem?** No passo 2 só combinas linhas que já têm zero na coluna 1. Zero menos um múltiplo de zero continua a ser zero, por isso **não estragas o que já fizeste**.

## 2.2 Método

No **passo $k$** (para $k = 1,\dots,n-1$):

- o **pivô** é o elemento $a_{kk}$ (com o valor que tem nesse momento)
- para cada linha abaixo, $i = k+1,\dots,n$, calcula-se o **multiplicador**

$$m_{ik} = \frac{a_{ik}}{a_{kk}} = \frac{\text{o que quero eliminar}}{\text{pivô}}$$

- e atualiza-se a linha:

$$L_i \leftarrow L_i - m_{ik}\,L_k$$

ou seja,

$$a_{ij} \leftarrow a_{ij} - m_{ik}\,a_{kj}, \qquad b_i \leftarrow b_i - m_{ik}\,b_k$$

Aqui, $i$ é a linha a modificar, $k$ é a linha do pivô (e a coluna a limpar) e $j$ percorre as colunas $k+1,\dots,n$.

**Porque dá zero?**

$$a_{ik} - \frac{a_{ik}}{a_{kk}}\,a_{kk} = 0$$

O multiplicador é escolhido precisamente para isso.

### Em MATLAB

```matlab
function [A, b] = elimGauss(A, b)
  n = length(b);
  for k = 1:n-1
    i = k+1:n;                    % linhas abaixo do pivo
    j = k+1:n;                    % colunas a direita do pivo
    m = A(i,k) / A(k,k);          % coluna de multiplicadores
    A(i,j) = A(i,j) - m*A(k,j);   % coluna x linha = bloco inteiro
    b(i)   = b(i)   - m*b(k);
  end
end
```

Os elementos abaixo da diagonal **não são postos a zero** pelo código, porque nunca mais são precisos. Por isso resolve-se assim:

```matlab
[U, beta] = elimGauss(A, b);
x = subInversa(triu(U), beta)
```

### E se o pivô for zero?

Não se pode dividir. Se houver mais abaixo, na mesma coluna, um elemento não nulo, **trocam-se as linhas**. Se não houver nenhum, a matriz é **singular** e não há solução única. A forma sistemática de escolher a linha é o tema do Bloco 3.

### Complexidade

No passo $k$, sejam $r = n-k$ as linhas por tratar. Fazes:

|Tarefa|$\times,\ \div$|$+,\ -$|
|---|---|---|
|Multiplicadores|$r$|0|
|Atualizar o bloco de $A$|$r^2$|$r^2$|
|Atualizar $b$|$r$|$r$|

Somando para $r = 1,\dots,n-1$:

- adições/subtrações: $\dfrac{n^3-n}{3}$
- multiplicações/divisões: $\dfrac{2n^3+3n^2-5n}{6}$

$$N_{OP} = \frac{4n^3+3n^2-7n}{6} = \frac{2n^3}{3} + \mathcal{O}(n^2)$$

Este valor é **só da eliminação** (incluindo $b$). A substituição inversa acrescenta $n^2$.

**Visualização:** os blocos a atualizar são quadrados de lado $n-1, n-2, \dots, 1$. Empilhados, formam uma **pirâmide**, cujo volume é cerca de $n^3/3$. Com duas operações por posição, obtém-se $2n^3/3$.

**Consequência:** se $n$ duplica, o custo da eliminação fica cerca de **8 vezes** maior. A parte cara é a eliminação, não a substituição.

### Erros comuns

- Trocar o sinal: se $m = -2$, então $L_i - (-2)L_k = L_i + 2L_k$.
- Esquecer de aplicar a operação a $b$.
- Usar no passo 2 os valores **originais** em vez dos já atualizados.
- Calcular $m$ ao contrário (pivô a dividir pelo elemento).
- No passo $k$, usar como linha de referência outra que não a linha $k$, o que pode destruir zeros já criados.

## 2.3 Exemplo trabalhado

$$\left[\begin{array}{rrr|r} 2 & 1 & -1 & 1 \\ 4 & 5 & 0 & 14 \\ -2 & 5 & 6 & 26 \end{array}\right]$$

**Passo 1.** Pivô $= 2$. Multiplicadores: $m_{21} = 4/2 = 2$ e $m_{31} = -2/2 = -1$.

- $L_2 \leftarrow L_2 - 2L_1$
- $L_3 \leftarrow L_3 + L_1$

$$\left[\begin{array}{rrr|r} 2 & 1 & -1 & 1 \\ 0 & 3 & 2 & 12 \\ 0 & 6 & 5 & 27 \end{array}\right]$$

**Passo 2.** Pivô $= 3$. Multiplicador: $m_{32} = 6/3 = 2$.

- $L_3 \leftarrow L_3 - 2L_2$

$$\left[\begin{array}{rrr|r} 2 & 1 & -1 & 1 \\ 0 & 3 & 2 & 12 \\ 0 & 0 & 1 & 3 \end{array}\right]$$

**Substituição inversa:**

1. $x_3 = 3/1 = 3$
2. $x_2 = (12 - 2\cdot 3)/3 = 2$
3. $x_1 = (1 - 1\cdot 2 - (-1)\cdot 3)/2 = 1$

Solução: $x = (1,2,3)^T$.

### Truque para o teste: coluna de controlo

Acrescenta a cada linha a **soma de todos os seus elementos** (incluindo $b$) e aplica-lhe as mesmas operações. No fim de cada operação, esse número tem de continuar a ser a soma da nova linha.

|Operação|Conta na coluna de controlo|Soma da nova linha|
|---|---|---|
|início, $L_1, L_2, L_3$||$3,\ 23,\ 35$|
|$L_2 - 2L_1$|$23 - 2\cdot 3 = 17$|$0+3+2+12 = 17$ ✓|
|$L_3 + L_1$|$35 + 3 = 38$|$0+6+5+27 = 38$ ✓|
|$L_3 - 2L_2$|$38 - 2\cdot 17 = 4$|$0+0+1+3 = 4$ ✓|

Se não bater certo, sabes **logo em que linha** te enganaste.

## 2.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`: **Exercício 3, alíneas a), b) e c)**, usando `elimGauss` seguido de `subInversa`.

O enunciado pede a função `metGauss`, que inclui a escolha parcial de pivô. Por isso, repete estas alíneas com `metGauss` depois do Bloco 3, e deixa a **3 d)** e o **Exercício 4** para essa altura.

---

## Testa-te antes de avançar

Tenta responder sem olhar:

1. Porque é que a substituição inversa começa na última linha?
2. No passo $k$, que linhas e colunas mudam?
3. Porque é que o passo 2 não destrói os zeros do passo 1?
4. Se $n$ passar de $100$ para $200$, quanto aumenta aproximadamente o custo da eliminação? E o da substituição?

# Blocos 3 e 4

---

# Bloco 3: Instabilidade e escolha parcial de pivô

## 3.1 Fundamento e intuição

A eliminação de Gauss do Bloco 2 tem dois problemas.

**Problema 1: pivô zero.** O método pára, mesmo que o sistema tenha solução única. Em $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ o primeiro pivô é $0$, mas basta trocar as linhas.

**Problema 2: pivô muito pequeno.** É mais traiçoeiro, porque o método **não pára**: dá um resultado, mas pode estar completamente errado.

O computador guarda um número limitado de algarismos. Um pivô pequeno gera um **multiplicador enorme**, e ao fazer

$$a_{ij} - m_{ik}\,a_{kj}$$

a parcela $m_{ik}a_{kj}$ é tão grande que o $a_{ij}$ original **desaparece no arredondamento**.

**Analogia:** é como pesar um camião com uma carta em cima numa balança de camiões. A carta existe, mas a balança não a regista. Se mais tarde precisares de saber o peso da carta, a informação já se perdeu.

```
pivô pequeno → multiplicador grande → os dados originais são "esmagados" → erro
```

### O exemplo que tens de saber explicar

$$\begin{cases}\varepsilon x_1 + x_2 = 1\\ x_1 - x_2 = 0\end{cases} \qquad \text{solução exata: } x_1 = x_2 = \frac{1}{1+\varepsilon}$$

Com $\varepsilon = 10^{-5}$, a solução é aproximadamente $(0.99999,\ 0.99999)$. Vamos calcular com **5 algarismos significativos**.

**Sem troca.** $m_{21} = 1/10^{-5} = 10^5$.

- Novo $a_{22} = -1 - 10^5 = -100001$, que é arredondado para $-100000$. **O $-1$ desapareceu.**
- Novo $b_2 = 0 - 10^5 = -10^5$.
- Logo $\tilde x_2 = 1$ e $\tilde x_1 = (1 - 1)/10^{-5} = 0$.

$x_1$ tem **100% de erro**. Repara porquê: $\tilde x_2$ tem um erro minúsculo, mas em $x_1 = (1 - x_2)/\varepsilon$ subtraem-se números quase iguais e o resultado é dividido por um número minúsculo, o que amplia o erro.

**Com troca.** Agora o pivô é $1$ e $m_{21} = 10^{-5}$.

- Novo $a_{22} = 1 + 10^{-5}$, arredondado para $1$.
- Novo $b_2 = 1$.
- Logo $\tilde x_2 = 1$ e $\tilde x_1 = 1$. Ambos **excelentes**.

## 3.2 Método: escolha parcial de pivô

No início de cada passo $k$:

1. Olha para a coluna $k$, **da diagonal para baixo**.
2. Encontra o elemento de **maior valor absoluto**: $\displaystyle|a_{\ell k}| = \max_{k\le i\le n}|a_{ik}|$
3. Se $\ell \ne k$, troca as linhas $\ell$ e $k$, **incluindo $b$**.
4. Elimina como no Bloco 2.

```
passo 2:   ■ ■ ■ ■
           0 ■ ■ ■  ┐
           0 ■ ■ ■  │ procurar o maior em módulo
           0 ■ ■ ■  ┘ só nesta parte da coluna 2
```

**Garantias:**

- Todos os multiplicadores satisfazem $|m_{ik}| \le 1$, porque o pivô é o maior da coluna.
- Se $A$ é não singular, há sempre um pivô não nulo, logo o método chega ao fim.

A **escolha total** procura o maior elemento em todo o bloco restante, trocando linhas e colunas. É mais cara, obriga a reordenar as incógnitas e raramente se usa.

A escolha parcial reduz a instabilidade do **algoritmo**, mas não cura um **problema** mal condicionado (Bloco 7).

### Em MATLAB

```matlab
function x = metGauss(A, b)
  n = length(b);
  for k = 1:n-1
    [~, p] = max(abs(A(k:n,k)));
    l = p + k - 1;               % converter para o indice na matriz
    if l ~= k
      A([k l], k:n) = A([l k], k:n);
      b([k l]) = b([l k]);
    end
    i = k+1:n;  j = k+1:n;
    A(i,k) = A(i,k) / A(k,k);
    A(i,j) = A(i,j) - A(i,k)*A(k,j);
    b(i)   = b(i)   - A(i,k)*b(k);
  end
  x = subInversa(triu(A), b);
end
```

### O que acontece ao determinante

|Operação|Efeito em $\det$|
|---|---|
|$L_i \leftarrow L_i - mL_k$|não muda|
|trocar duas linhas|muda o sinal|
|multiplicar uma linha por $\alpha$|multiplica por $\alpha$|

A eliminação usa só as duas primeiras. Como o determinante de $U$ é o produto da diagonal:

$$\det A = (-1)^{s}\,u_{11}u_{22}\cdots u_{nn}$$

onde $s$ é o **número de trocas efetivamente feitas**.

### Erros comuns

- Escolher o maior **com sinal** em vez do maior em módulo: entre $2$ e $-5$, o pivô é $-5$.
- Procurar também nas linhas acima da diagonal.
- Esquecer de trocar $b$.
- Escolher todos os pivôs no início. A escolha faz-se **passo a passo**, com os valores atualizados.
- Em MATLAB, esquecer o `+ k - 1` no índice devolvido por `max`.

## 3.3 Exemplo trabalhado

$$\left[\begin{array}{rrr|r}1&2&1&8\\2&2&4&18\\4&4&2&18\end{array}\right]$$

**Passo 1.** Coluna 1: $(1,2,4)$. O maior é $4$, na linha 3. Troca $L_1 \leftrightarrow L_3$.

$$\left[\begin{array}{rrr|r}4&4&2&18\\2&2&4&18\\1&2&1&8\end{array}\right] \xrightarrow[L_3 - 0.25L_1]{L_2 - 0.5L_1} \left[\begin{array}{rrr|r}4&4&2&18\\0&0&3&9\\0&1&0.5&3.5\end{array}\right]$$

**Passo 2.** Coluna 2, da diagonal para baixo: $(0, 1)$. Troca $L_2 \leftrightarrow L_3$. Sem troca, o método parava aqui.

$$\left[\begin{array}{rrr|r}4&4&2&18\\0&1&0.5&3.5\\0&0&3&9\end{array}\right]$$

**Substituição inversa:** $x_3 = 3$, $x_2 = 3.5 - 0.5\cdot 3 = 2$, $x_1 = (18 - 4\cdot2 - 2\cdot3)/4 = 1$.

**Determinante:** houve $s = 2$ trocas, logo $\det A = (-1)^2 \cdot 4\cdot1\cdot3 = 12$.

## 3.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`: **Exercício 3, a), b), c) e d)** com `metGauss`, e **Exercício 4**.

Nos sistemas do 3, observa os pivôs: em que casos há trocas, e o que acontece no último pivô.

---

# Bloco 4: Decomposição LU

## 4.1 Fundamento e intuição

Imagina que tens de resolver $Ax=b$ para **100 vetores $b$ diferentes**. Com Gauss, repetias 100 vezes a parte cara, sempre com as mesmas contas sobre $A$. Só muda o que acontece a $b$.

A ideia é **fazer a eliminação uma vez e guardar a receita**:

- $U$ é o **resultado** da eliminação.
- $L$ é o **registo** dos multiplicadores usados.

E verifica-se que

$$A = LU$$

**Analogia:** é como fatorizar um número, $15 = 3\times5$. Aqui fatorizamos uma matriz em duas fáceis de usar.

**Porque funciona?** Na eliminação, cada linha de $U$ é a linha de $A$ menos múltiplos das linhas de pivô. Invertendo, **cada linha de $A$ é a linha de $U$ mais esses múltiplos**. Para a linha 3:

$$A_{3} = m_{31}U_{1} + m_{32}U_{2} + 1\cdot U_{3}$$

Os coeficientes $(m_{31}, m_{32}, 1)$ são exatamente a linha 3 de $L$.

### Matrizes de eliminação

Cada passo da eliminação é uma multiplicação à esquerda por

$$M_k = I - m_ke_k^T, \qquad m_k = (0,\dots,0,m_{k+1,k},\dots,m_{nk})^T$$

onde $e_k$ é a coluna $k$ da identidade. $M_k$ é a identidade com **os simétricos dos multiplicadores** na coluna $k$, abaixo da diagonal. Assim,

$$M_{n-1}\cdots M_2M_1A = U$$

**A inversa é imediata:** $M_k^{-1} = I + m_ke_k^T$. Para desfazer "subtrair", "somas".

Demonstração:

$$(I - m_ke_k^T)(I + m_ke_k^T) = I - m_k\,(e_k^Tm_k)\,e_k^T = I$$

porque $e_k^Tm_k$ é a componente $k$ de $m_k$, que é **zero**.

Logo:

$$A = \underbrace{M_1^{-1}M_2^{-1}\cdots M_{n-1}^{-1}}_{L}\,U$$

Neste produto, por esta ordem, os multiplicadores **encaixam nas suas posições sem se misturarem**:

$$L = \begin{pmatrix}1&0&0\\m_{21}&1&0\\m_{31}&m_{32}&1\end{pmatrix}$$

O produto $M_2M_1$ **não** tem esta propriedade: aparecem termos cruzados.

## 4.2 Método

### Construir $L$ e $U$

1. Faz a eliminação de Gauss **sem trocas**.
2. $U$ é a matriz triangular superior final.
3. $L$ tem $1$ na diagonal, cada $m_{ik}$ na posição $(i,k)$ e zeros acima.

```matlab
function [L, U] = decompLU(A)    % sem escolha de pivo
  n = size(A,1);
  L = eye(n);
  for k = 1:n-1
    i = k+1:n;
    L(i,k) = A(i,k) / A(k,k);
    A(i,k:n) = A(i,k:n) - L(i,k)*A(k,k:n);
  end
  U = triu(A);
end
```

### Resolver o sistema

$$Ax = b \iff L(\underbrace{Ux}_{y}) = b$$

1. $Ly = b$, por substituição **direta**
2. $Ux = y$, por substituição **inversa**

```
b ──[ L, descer ]──> y ──[ U, subir ]──> x
```

**Custo:** a decomposição custa cerca de $\frac{2}{3}n^3$ e faz-se **uma vez**. Cada novo $b$ custa apenas $2n^2 - n$ (a diagonal de $L$ é $1$, por isso não há divisões em $Ly=b$).

### Existência

Seja $A_k$ a **submatriz principal liderante** de ordem $k$ (as primeiras $k$ linhas e colunas).

> Se $A$ é invertível, admite decomposição LU se e só se $\det A_k \ne 0$ para $k = 1,\dots,n-1$.

**Intuição:** sem trocas, as somas de múltiplos de linhas não alteram estes determinantes, logo

$$\det A_k = u_{11}u_{22}\cdots u_{kk} \quad\Rightarrow\quad u_{kk} = \frac{\det A_k}{\det A_{k-1}}$$

(com $\det A_0 = 1$). Ou seja, **condição sobre os $\det A_k$ = nenhum pivô é zero**.

Exemplo: $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ é invertível, mas $\det A_1 = 0$, por isso não tem LU.

### Unicidade

Se $A$ invertível tiver duas decomposições, $L_1U_1 = L_2U_2$, então

$$L_2^{-1}L_1 = U_2U_1^{-1}$$

O lado esquerdo é triangular inferior com diagonal $1$. O direito é triangular superior. Uma matriz que é as duas coisas só pode ser $I$. Logo $L_1 = L_2$ e $U_1 = U_2$.

### Erros comuns

- Pôr em $L$ os multiplicadores com o sinal trocado. Com $L_i - m L_k$, em $L$ entra $m$.
- Esquecer os $1$ na diagonal de $L$.
- Resolver primeiro com $U$. A ordem é $L$ e depois $U$.
- Aplicar também a eliminação a $b$ e depois resolver $Ly=b$: estarias a transformar $b$ duas vezes.
- Confundir "não ter LU" com "ser singular".

## 4.3 Exemplo trabalhado

Usamos a matriz do exemplo do Bloco 2:

$$A = \begin{pmatrix}2&1&-1\\4&5&0\\-2&5&6\end{pmatrix}$$

Os multiplicadores foram $m_{21}=2$, $m_{31}=-1$ e $m_{32}=2$. Logo:

$$L = \begin{pmatrix}1&0&0\\2&1&0\\-1&2&1\end{pmatrix}, \qquad U = \begin{pmatrix}2&1&-1\\0&3&2\\0&0&1\end{pmatrix}$$

**Verificação de uma linha:** $-1\cdot U_1 + 2\cdot U_2 + U_3 = (-2,\,5,\,6)$ ✓

**Existência:** $\det A_1 = 2$ e $\det A_2 = 6$, ambos não nulos. Os pivôs são $2$, $6/2 = 3$ e o terceiro é $1$.

**Resolver com um $b$ novo**, $b = (2, 3, -3)^T$, sem repetir a eliminação.

$Ly = b$:

- $y_1 = 2$
- $y_2 = 3 - 2\cdot2 = -1$
- $y_3 = -3 - (-1)\cdot2 - 2\cdot(-1) = 1$

$Ux = y$:

- $x_3 = 1$
- $x_2 = (-1 - 2\cdot1)/3 = -1$
- $x_1 = (2 - 1\cdot(-1) - (-1)\cdot1)/2 = 2$

Solução: $x = (2,-1,1)^T$.

## 4.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`:

- **Exercício 5, a), b) e c)**
- **Exercício 6, a), b) e d)**
- **Exercício 7, a) e b)**

As alíneas **5 d), 5 e) e 6 c)** usam o comando `lu` do MATLAB, que faz trocas de linhas. Ficam para o Bloco 5.

---

## Testa-te antes de avançar

1. Porque é que um pivô pequeno é perigoso, mesmo não sendo zero?
2. Com escolha parcial, porque é que $|m_{ik}|\le1$?
3. O que guarda $L$ e o que guarda $U$?
4. Porque compensa usar LU quando há vários vetores $b$?
5. Dá um exemplo de matriz invertível sem decomposição LU.

# Blocos 5, 6 e 7

---

# Bloco 5: Decomposição PA = LU

## 5.1 Fundamento e intuição

No Bloco 4, $A = LU$ exigia eliminação **sem trocas**. No Bloco 3, vimos que as trocas são necessárias: para evitar pivôs nulos e para controlar a instabilidade.

A solução é juntar as duas ideias. Imagina que, por magia, sabias de antemão todas as trocas que ias fazer. Podias **reordenar as linhas de $A$ logo no início** e depois eliminar sem trocas. Essa reordenação é $PA$, e portanto

$$PA = LU$$

Trocar linhas de um sistema é só mudar a ordem das equações. **A solução $x$ não muda.**

## 5.2 Método

### Matrizes de permutação

$P_{ij}$ é a identidade com as linhas $i$ e $j$ trocadas.

- $P_{ij}A$ (à **esquerda**) troca **linhas** de $A$.
- $AP_{ij}$ (à **direita**) troca **colunas** de $A$.
- $P_{ij}^{-1} = P_{ij}$: trocar duas vezes repõe tudo.

A permutação global é $P = P_{n-1}\cdots P_2P_1$ (a primeira troca fica mais à direita). Para uma $P$ geral, $P^{-1} = P^T$, mas $P$ pode não ser igual a $P^{-1}$.

Basta guardar um **vetor de permutação**: $p = (3,1,2)$ significa que $PA$ tem as linhas 3, 1 e 2 de $A$. Em MATLAB, `P*A` é o mesmo que `A(p,:)`.

### Algoritmo à mão

Em cada passo $k$:

1. Escolhe o pivô (maior em módulo da diagonal para baixo).
2. Troca as linhas da matriz, **o vetor $p$ e os multiplicadores já guardados**.
3. Elimina e guarda os novos multiplicadores.

O ponto 2 é o que mais se esquece: **o multiplicador pertence à linha e viaja com ela**.

### Resolver o sistema

$$Ax=b \iff PAx = Pb \iff LUx = Pb$$

1. Permutar: $c = Pb$
2. $Ly = c$ (substituição direta)
3. $Ux = y$ (substituição inversa)

### Determinante

De $PA = LU$ vem $\det P\cdot\det A = 1\cdot\det U$. Como $\det P = (-1)^s$, com $s$ o número de trocas:

$$\det A = (-1)^s\prod_{i=1}^{n}u_{ii}$$

### MATLAB

|Comando|O que devolve|
|---|---|
|`[L,U,P] = lu(A)`|$PA = LU$, com $L$ triangular inferior de diagonal $1$|
|`[L,U] = lu(A)`|$A = LU$, em que este `L` é $P^TL$: uma triangular **com as linhas baralhadas**|

**Atenção a um pormenor dos slides:** no exemplo da página 52 calcula-se `P*L*U` para recuperar $A$. Funciona ali porque há uma só troca e $P^T = P$. Em geral, o correto é `P'*L*U`.

### Erros comuns

- Resolver $Ly = b$ em vez de $Ly = Pb$.
- Não trocar os multiplicadores juntamente com as linhas.
- Trocar a diagonal de $L$. Só se trocam as colunas **já preenchidas** abaixo da diagonal.
- Contar passos em vez de **trocas efetivas** no determinante.

## 5.3 Exemplo trabalhado

A matriz do exemplo do Bloco 3:

$$A = \begin{pmatrix}1&2&1\\2&2&4\\4&4&2\end{pmatrix}$$

|Momento|$p$|Multiplicadores (linha 2; linha 3)|
|---|---|---|
|início|$(1,2,3)$|nenhum|
|troca $L_1\leftrightarrow L_3$|$(3,2,1)$|nenhum|
|eliminar coluna 1|$(3,2,1)$|$0.5;\ 0.25$|
|troca $L_2\leftrightarrow L_3$|$(3,1,2)$|$0.25;\ 0.5$|
|eliminar coluna 2 ($m_{32}=0$)|$(3,1,2)$|$0.25;\ 0.5$|

$$P = \begin{pmatrix}0&0&1\\1&0&0\\0&1&0\end{pmatrix},\quad L = \begin{pmatrix}1&0&0\\0.25&1&0\\0.5&0&1\end{pmatrix},\quad U = \begin{pmatrix}4&4&2\\0&1&0.5\\0&0&3\end{pmatrix}$$

**Resolver** com $b = (1,8,4)^T$:

- $Pb = (4,1,8)^T$
- $Ly = Pb$: $y = (4,\ 0,\ 6)^T$
- $Ux = y$: $x_3 = 2$, $x_2 = -1$, $x_1 = 1$

**Determinante:** 2 trocas, logo $\det A = 4\cdot1\cdot3 = 12$.

## 5.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`: **Exercício 5, d) e e)** e **Exercício 6, c)**.

---

# Bloco 6: Normas vetoriais e matriciais

## 6.1 Fundamento e intuição

No Bloco 7 queremos dizer "o erro é pequeno". Mas o erro é um **vetor**. Uma **norma** resume um vetor (ou uma matriz) num único número que mede o seu tamanho.

Uma norma tem de verificar:

1. $\|x\|\ge0$, e $\|x\|=0 \iff x = 0$
2. $\|\alpha x\| = |\alpha|\,\|x\|$
3. $\|x+y\|\le\|x\|+\|y\|$ (desigualdade triangular)

Uma **norma matricial induzida** mede o **maior fator de ampliação** que a matriz consegue aplicar a um vetor:

$$\|A\| = \max_{x\ne0}\frac{\|Ax\|}{\|x\|}$$

Imagina $A$ como uma lente que estica vetores: $\|A\|$ é o máximo que ela estica.

## 6.2 Fórmulas

|Norma|Vetor|Matriz induzida|
|---|---|---|
|$1$|soma dos módulos|maior soma de módulos por **coluna**|
|$\infty$|maior módulo|maior soma de módulos por **linha**|
|$2$|$\sqrt{\sum\|x_i\|^2}$|$\sqrt{\rho(A^*A)}$|

Aqui $\rho$ é o **raio espectral**, o maior valor próprio em módulo.

**Mnemónica:** o "1" é um traço **vertical** (colunas); o "∞" está **deitado** (linhas).

**Porque é que a norma $\infty$ são as linhas?** Com $\|x\|_\infty = 1$, cada $|x_j|\le1$. A componente $i$ de $Ax$ é máxima quando cada $x_j = \pm1$ tem o sinal de $a_{ij}$, e vale então $\sum_j|a_{ij}|$. A pior linha dá a norma.

**Norma de Frobenius:** $\|A\|_F = \sqrt{\sum_{i,j}|a_{ij}|^2}$. **Não é induzida**: uma norma induzida dá sempre $\|I\|=1$, mas $\|I_n\|_F = \sqrt n$.

### Propriedades das normas induzidas

- $\|Ax\|\le\|A\|\,\|x\|$ (a mais usada)
- $\|AB\|\le\|A\|\,\|B\|$
- $\|I\| = 1$

### Erros comuns

- Esquecer os módulos.
- Trocar linhas com colunas.
- Somar a matriz toda.
- Em MATLAB, assumir que `norm(A)` é a norma $\infty$. Por omissão é a norma $2$.

## 6.3 Exemplo trabalhado

$x = (3,-4,0)^T$:

- $\|x\|_1 = 7$
- $\|x\|_2 = 5$
- $\|x\|_\infty = 4$

$A = \begin{pmatrix}1&-2\\3&4\end{pmatrix}$:

- $\|A\|_1 = \max(1+3,\ 2+4) = 6$
- $\|A\|_\infty = \max(1+2,\ 3+4) = 7$
- $\|A\|_F = \sqrt{30}$

O vetor que atinge a norma $\infty$ é $x=(1,1)^T$: $Ax = (-1,7)^T$.

## 6.4 Exercícios recomendados

Nenhum exercício da ficha fica completo só com normas. São a ferramenta para os exercícios do Bloco 7.

---

# Bloco 7: Condicionamento de sistemas lineares

## 7.1 Fundamento e intuição

Um problema é **mal condicionado** quando **pequenas alterações nos dados provocam grandes alterações na solução**.

Geometricamente, num sistema $2\times2$ cada equação é uma reta:

```
 BEM condicionado                MAL condicionado
 retas quase perpendiculares     retas quase paralelas

      \   /                      ______------
       \ /                 ------______
        X                  (cruzam-se num ângulo mínimo;
       / \                  mexer um pouco numa reta
      /   \                 faz o ponto deslizar muito)
```

**Distinção essencial:**

- **Instabilidade** é um defeito do **algoritmo** (melhora-se com pivô).
- **Mau condicionamento** é uma característica do **problema** (o pivô não o resolve).

## 7.2 Fórmulas

### Número de condição

$$\text{cond}(A) = \|A\|\,\|A^{-1}\|$$

- Depende da norma.
- Para normas induzidas, $\text{cond}(A)\ge1$, porque $1 = \|AA^{-1}\|\le\|A\|\,\|A^{-1}\|$.
- Perto de $1$: bem condicionado. Muito grande: mal condicionado.

### Perturbação só em $b$

Se $A(x+\delta x) = b+\delta b$:

1. Subtraindo $Ax = b$: $\delta x = A^{-1}\delta b$, logo $\|\delta x\|\le\|A^{-1}\|\,\|\delta b\|$
2. De $b = Ax$: $\|b\|\le\|A\|\,\|x\|$, logo $\dfrac{1}{\|x\|}\le\dfrac{\|A\|}{\|b\|}$
3. Multiplicando as duas:

$$\boxed{\frac{\|\delta x\|}{\|x\|}\le\text{cond}(A)\,\frac{\|\delta b\|}{\|b\|}}$$

Em palavras: **erro relativo na solução ≤ fator de ampliação × erro relativo nos dados**.

### Perturbação em $A$ e em $b$

Se $\|\delta A\| < 1/\|A^{-1}\|$:

$$\frac{\|\delta x\|}{\|x\|}\le\frac{\text{cond}(A)}{1-\text{cond}(A)\frac{\|\delta A\|}{\|A\|}}\left(\frac{\|\delta A\|}{\|A\|}+\frac{\|\delta b\|}{\|b\|}\right)$$

**De onde vem:** expandindo $(A+\delta A)(x+\delta x) = b+\delta b$ obtém-se $\delta x = A^{-1}(\delta b - \delta A\,x - \delta A\,\delta x)$. Aplicam-se normas, passa-se o termo com $\|\delta x\|$ para a esquerda (daí o denominador) e divide-se por $\|x\|$.

Se $\delta A$ for muito pequeno, o denominador é quase $1$ e $\frac{\|\delta x\|}{\|x\|}\lesssim \text{cond}(A)\left(\frac{\|\delta A\|}{\|A\|}+\frac{\|\delta b\|}{\|b\|}\right)$.

### Quando os dados são aproximações

- $k$ **casas decimais corretas** significam que o erro em cada componente é no máximo $0.5\times10^{-k}$.
- A fórmula tem $\|b\|$, o valor **exato**. Se só conheces $\tilde b$, usa $\|b\|\ge\|\tilde b\|-\|\delta b\|$ para continuares a ter um majorante.

### Regra prática

Se $\text{cond}(A)\approx10^p$, podes perder até cerca de $p$ algarismos significativos.

### Em MATLAB

|Comando|O que faz|
|---|---|
|`cond(A,1)`, `cond(A,inf)`, `cond(A)`|número de condição (o último usa a norma 2)|
|`condest(A)`|estimativa na norma 1|
|`rcond(A)`|estimativa de $1/\text{cond}_1(A)$; perto de $0$ é mau sinal|

Calcular $A^{-1}$ é caro, e pouco fiável se $A$ for mal condicionada. Daí existirem as estimativas. O exemplo clássico de mau condicionamento são as **matrizes de Hilbert**.

### Erros comuns

- Usar o **determinante** para avaliar o condicionamento. $0.1\,I_{20}$ tem determinante $10^{-20}$ e número de condição $1$.
- Misturar normas diferentes na mesma conta.
- Tratar o majorante como se fosse o erro real.
- Concluir que um **resíduo** $b - A\tilde x$ pequeno garante um erro pequeno.

## 7.3 Exemplo trabalhado

$$A = \begin{pmatrix}1&1\\1&1.01\end{pmatrix},\qquad A^{-1} = \begin{pmatrix}101&-100\\-100&100\end{pmatrix}$$

$\text{cond}_\infty(A) = 2.01\times201 = 404.01$.

||$b$|solução|
|---|---|---|
|original|$(2,\ 2.01)^T$|$(1,\ 1)^T$|
|perturbado|$(2,\ 2.02)^T$|$(0,\ 2)^T$|

- Erro relativo nos dados: $0.01/2.01\approx0.5\%$
- Erro relativo na solução: $1/1 = 100\%$
- Majorante: $404.01\times0.01/2.01 = 2.01$, ou seja, $201\%$

O erro real ($100\%$) respeita o majorante. E repara: $(0,2)^T$ usado no sistema **original** deixa um resíduo de apenas $0.01$, apesar de estar totalmente errado.

## 7.4 Exercícios recomendados

De `ExerciciosSistemas.pdf`: **Exercícios 8, 9, 10, 11, 12 e 13**.

---

# Revisão final

## Que ferramenta usar?

|Se o enunciado...|Usa|
|---|---|
|dá uma matriz triangular|substituição direta ou inversa|
|pede para resolver um sistema geral|Gauss com escolha parcial de pivô|
|tem vários $b$ para a mesma $A$|$PA = LU$|
|pede o determinante|produto dos pivôs, com o sinal das trocas|
|fala em perturbações ou erros nos dados|número de condição e majorantes|

## Simulação de teste

No `Teste2.pdf`, faz os **Exercícios 1 e 2** sem consultar o guião. Os exercícios 3 a 5 desse teste são de outra matéria (equações não lineares) e não estão cobertos aqui.

## Testa-te

1. Porque é que em $PA=LU$ se resolve $Ly = Pb$?
2. Que norma matricial usa as somas por linhas?
3. Qual é a diferença entre instabilidade e mau condicionamento?
4. Um resíduo pequeno garante uma boa solução? Porquê?