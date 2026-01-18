### **Capítulo: Extrair Função (Extract Function)**

**Contexto e Definições**

- **Terminologia:** Anteriormente conhecida como "Extrair método" (Extract Method).
- **Operação Inversa:** Internalizar função (Inline Function).
- **Conceito:** Observar um fragmento de código, compreender sua função e isolá-lo em sua própria função com um nome que descreva o seu propósito.

#### **1. Motivação**

- **Intenção vs. Implementação:** O critério principal para extrair uma função não é o tamanho ou a reutilização, mas a separação entre a intenção (o que o código faz) e a implementação (como ele faz).
- **Clareza do Código:** Se é necessário esforço para entender o que um fragmento de código faz, ele deve ser extraído. O nome da nova função deve tornar o propósito evidente, eliminando a necessidade de analisar o corpo da função para entender o fluxo.
- **Tamanho da Função:**
  - O autor defende o uso de funções muito pequenas (frequentemente de uma única linha).
  - O tamanho do código não importa desde que o nome da função seja mais descritivo do que a implementação em si (exemplo: `highlight` chamando `reverse` em Smalltalk).
- **Desempenho:** A preocupação com o custo de chamadas de função é, na maioria das vezes, obsoleta. Compiladores modernos e técnicas de cache frequentemente otimizam melhor códigos com funções menores.
- **Dica de Identificação:** Comentários dentro de uma função longa geralmente indicam um bom candidato para extração; o texto do comentário costuma servir como um bom nome para a nova função.

#### **2. Procedimento de Refatoração**

O documento detalha um processo passo a passo rigoroso para realizar a extração com segurança:

- **Criação e Nomenclatura:**
  - Crie uma nova função e nomeie-a baseada no _propósito_ do código, não em como ele funciona.
  - Se não conseguir encontrar um nome significativo, não extraia o código. É aceitável extrair, tentar nomear e, se falhar, reverter (internalizar) a função.
- **Cópia e Escopo:**
  - Copie o código original para a nova função.
  - Se a linguagem permitir, prefira criar a função aninhada inicialmente para reduzir problemas de escopo de variáveis.
- **Verificação de Variáveis:**
  - Verifique referências a variáveis locais do escopo original que não existem na função extraída.
  - Passe essas variáveis como parâmetros.
  - Se uma variável é usada apenas dentro do código extraído, mova sua declaração para dentro da nova função.
- **Tratamento de Variáveis Modificadas:**
  - Se uma variável local recebe atribuição de valor (é modificada), ela requer atenção especial.
  - Se apenas uma variável é modificada, trate a extração como uma consulta (query) e atribua o resultado à variável original.
  - Se muitas variáveis são modificadas, interrompa a extração. Utilize outras técnicas como _Separar variável_ ou _Substituir variável temporária por consulta_ antes de tentar novamente.
- **Finalização:**
  - Compile o código após tratar as variáveis (se o ambiente permitir verificação em tempo de compilação).
  - Substitua o código original por uma chamada para a nova função.
  - Teste o código.
  - Procure por outros fragmentos de código duplicados ou similares e considere substituí-los pela chamada da nova função (usando _Substituir código internalizado por chamada de função_).

#### **3. Exemplos Práticos e Cenários**

**Cenário A: Sem variáveis fora de escopo (Simples)**

- Quando o código a ser extraído não interage com variáveis locais complexas, a refatoração é trivial.
- _Exemplo:_ Extração de `printBanner()` da função `printOwing`. O código é apenas cortado, colado na nova função e a chamada é inserida no local original.

**Cenário B: Usando variáveis locais (Leitura/Estruturas)**

- Quando o código usa variáveis locais mas não as reatribui, ou modifica apenas o conteúdo de uma estrutura (objeto/array) sem reatribuir a variável em si.
- _Solução:_ Passar as variáveis locais como parâmetros para a função extraída.
- _Exemplo:_ Extração de `printDetails(invoice, outstanding)` e `recordDueDate(invoice)`. As variáveis `invoice` e `outstanding` são passadas como argumentos.

**Cenário C: Atribuindo novo valor a uma variável local**

- Este é o caso mais complexo, geralmente envolvendo variáveis temporárias acumuladoras.
- _Procedimento Detalhado no Exemplo (`calculateOutstanding`):_
  1.  **Deslocar instruções:** Mover a declaração da variável (`outstanding`) para perto de onde ela é usada antes de extrair.
  2.  **Extrair e Retornar:** Copiar o código para a nova função e fazer com que ela retorne o valor calculado.
  3.  **Compilar e Substituir:** Na função original, substituir o bloco de código por: `const outstanding = calculateOutstanding(invoice);`.
  4.  **Renomeação Interna:** Dentro da nova função extraída, renomear a variável de retorno para algo genérico como `result` para seguir boas práticas de estilo.
  5.  **Imutabilidade:** Alterar a variável original para `const` após a extração, se possível.

#### **4. Considerações Adicionais e Técnicas Avançadas**

- **Múltiplos valores de retorno:** Se a extração exigir o retorno de múltiplas variáveis, o autor prefere reorganizar o código ou criar funções separadas para cada valor, em vez de retornar um registro com vários valores. O ideal é que uma função retorne apenas um valor.
- **Funções Aninhadas vs. Nível Superior:**
  - Extrair para uma função aninhada primeiro é mais seguro e permite verificar se a lógica faz sentido.
  - Se o objetivo final é mover a função para um contexto superior (outro arquivo ou classe), a dificuldade com variáveis ficará exposta apenas no momento de mover a função (Mover Função).
- **Clock Wrapper:** O autor menciona o uso de um `Clock.today` (um encapsulador) em vez de `Date.now()` direto, para garantir que os testes sejam determinísticos e erros sejam reproduzíveis.
