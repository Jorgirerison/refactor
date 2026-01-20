- Glossário:
  # 1. Extrair função (Extract Function)
  ## Procedimento
  ### Exemplos Práticos e Cenários
  # 2. Substituir variável temporária por consulta (Replace Temp with Query)
  ## Procedimento
  ### Exemplos Práticos e Cenários

---

# 1. Extrair função (Extract Function)

- primeiro passo da refatoração do capítulo 1
- **definição**: extrair um pedaço de código que tem um escopo ligeiramente diferente e caracteristico do comportamento original da função, e assim sendo fazer uma função própria para esse pedaço.
- **resalvas**: não há restrição de tamanho para esta ou qualquer outra função, contanto que o nome da função represente dignamente o verdadeiro objetivo da função e funcione como uma "documentação".

## Procedimento

1. Nomeei a função de acordo com o que ela **FAZ**(Intenção), e **NÃO COMO**(Implementação) ela faz.
   - Pense no nome mais caracteristico para tal. Porém se **não** conseguir isso indica que talvez não seja a hora de extrair essa "pseudo função" ainda.
   - Prefira aninhar funções, pois isso reduzirá a quantidade de variáveis fora do escopo.
2. Copie o código para a nova função.
3. Procure as variáveis que não estarão no escopo da função e portanto serão passadas como parâmetros.

### Exemplos Práticos e Cenários

**Cenário A: Sem variáveis fora de escopo (Simples)**

```javascript
function printOwing(invoice) {
  let outstanding = 0;

  console.log("***********************");
  console.log("**** Customer Owes ****");
  console.log("***********************");

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  // registra a data de vencimento (due date)

  const today = Clock.today;
  invoice.dueDate = new Date(
    today.getFullYear(),
    today.getMonth(),
    today.getDate() + 30,
  );

  // exibe detalhes
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
  console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

a parte que exibe o banner está praticamente clamando pra ser extraida.

```javascript
function printBanner() {
  console.log("***********************");
  console.log("**** Customer Owes ****");
  console.log("***********************");
}
```

logo a função final fica da seguinte forma:

```javascript
function printOwing(invoice) {
  let outstanding = 0;
  // (EXTRACAO):
  printBanner();

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  // registra a data de vencimento (due date)
  const today = Clock.today;
  invoice.dueDate = new Date(
    today.getFullYear(),
    today.getMonth(),
    today.getDate() + 30,
  );

  // exibe detalhes
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
  console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

de modo semelhante podemos fazer isso ao código que exibe os detalhes:

```javascript
function printDetails() {
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
  console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

-> *Note que os nomes até agora foram completamente CARACTERÍSTICOS para as *funções* extraidas.*

resultado final:

```javascript
function printOwing(invoice) {
  let outstanding = 0;
  // (EXTRACAO):
  printBanner();

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  // registra a data de vencimento (due date)
  const today = Clock.today;
  invoice.dueDate = new Date(
    today.getFullYear(),
    today.getMonth(),
    today.getDate() + 30,
  );

  // (EXTRACAO):
  printDetails();

  function printBanner() {
    console.log("***********************");
    console.log("**** Customer Owes ****");
    console.log("***********************");
  }

  function printDetails() {
    console.log(`name: ${invoice.customer}`);
    console.log(`amount: ${outstanding}`);
    console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
  }
}
```

---

**Cenário B: Usando variáveis locais (Leitura/Estruturas)**

```javascript
function printOwing(invoice) {
  let outstanding = 0;

  printBanner();

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  // registra a data de vencimento (due date)

  const today = Clock.today;
  invoice.dueDate = new Date(
    today.getFullYear(),
    today.getMonth(),
    today.getDate() + 30,
  );

  // exibe detalhes
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
  console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

é possível extrair a função de exibir detalhes para fora da própria função ao passar seus parâmetros:

```javascript
function printOwing(invoice) {
  let outstanding = 0;

  printBanner();

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  // registra a data de vencimento (due date)
  const today = Clock.today;
  invoice.dueDate = new Date(
    today.getFullYear(),
    today.getMonth(),
    today.getDate() + 30,
  );

  // (EXTRACAO)
  printDetails(invoice, outstanding);
}
function printDetails(invoice, outstanding) {
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
  console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

---

**Cenário C: Atribuindo novo valor a uma variável local**

```javascript
function printOwing(invoice) {
  let outstanding = 0;

  printBanner();

  // calcula o valor a pagar (outstanding)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  recordDueDate(invoice);
  printDetails(invoice, outstanding);
}
```

devido a ser o caso mais complicado esse refatoração será passo à passo:

1. deslocar a declaração da variável para perto do uso:

```javascript
function printOwing(invoice) {
  printBanner();
  // calcula o valor a pagar (outstanding)
  let outstanding = 0; // (<- DESLOQUEI)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  recordDueDate(invoice);
  printDetails(invoice, outstanding);
}
```

2. copia-se o código que deve-se extrair para a função final:

```javascript
function printOwing(invoice) {
  printBanner();
  // calcula o valor a pagar (outstanding)
  let outstanding = 0; // (<- DESLOQUEI)
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }

  recordDueDate(invoice);
  printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
  let outstanding = 0;
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }
  return outstanding;
}
```

dessa forma não necessito passar a variável `outstanding` novamente no escopo da função principal.

3. necessário agora apenas implementar na função principal armazenando na variável original.

```javascript
function printOwing(invoice) {
  printBanner();
  // calcula o valor a pagar (outstanding)
  let outstanding = calculateOutstanding(invoice);

  recordDueDate(invoice);
  printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
  let outstanding = 0;
  for (const o of invoice.orders) {
    outstanding += o.amount;
  }
  return outstanding;
}
```

4. finalizando verifico apenas se os nomes e das variáveis estão de acordo:

```javascript
function printOwing(invoice) {
  printBanner();
  // calcula o valor a pagar (outstanding)
  const outstanding = calculateOutstanding(invoice);

  recordDueDate(invoice);
  printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
  let result = 0;
  for (const o of invoice.orders) {
    result += o.amount;
  }
  return result;
}
```

---

# 2. Substituir variável temporária por consulta (Replace Temp with Query)

essa refatoração é essencial se estivermos dentro de uma classe, pois com ela usamos métodos específicos afim de usarmos valores fixos, pois assim não precisaremos mais passar variáveis `let varAntiga = ...` e sim chamaremos apenas o método onde quer que usarmos a função `this.chamaVariavel`.

## Procedimento

1. Verifique se a variável é fixa e não gera um valor diferente;
2. Se a variável não é apenas p/leitura, mas pode ser, faça a ser;
3. Teste;
4. Extraia para uma função;
5. Teste;
6. `Internalize` a variável para **remover a variável temporária**

### Exemplos Práticos e Cenários

```javascript
// class Order...
  constructor(quantity, item) {
    this._quantity = quantity;
    this._item = item;
  }

  get price() {
    var basePrice = this._quantity * this._item.price;
    var discountFactor = 0.98;
    if (basePrice > 1000) discountFactor -= 0.03;
    return basePrice * discountFactor;
  }
}
```

objetivo é fazer `basePrice` e `discountFactor` por métodos.

`basePrice` agora é constante, verifico e testo. Após isso extraio o lado direito da atribuição para um método de leitura:

```javascript
  get price() {
    const basePrice = this.BasePrice;
  }
  get basePrice() {
    return this._quantity * this._item.price;
  }
```

testo e aplico a `internalizar` variável.

```javascript
  get price() {
    // antes
    // const basePrice = this.BasePrice;
    var discountFactor = 0.98;
    if (this.basePrice > 1000) discountFactor -= 0.03;
    return this.basePrice * discountFactor;
  }
  get basePrice() {
    return this._quantity * this._item.price;
  }
```

agora repito com `discountFactor`:

```javascript
  get price() {
    // antes
    // const discountFactor = this.discountFactor;
    return this.basePrice * this.discountFactor;
  }
  get basePrice() {
    return this._quantity * this._item.price;
  }
  get discountFactor() {
    var discountFactor = 0.98;
    if (this.basePrice > 1000) discountFactor -= 0.03;
    return discountFactor
  }
```
