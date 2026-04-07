# Conceitos para a Defesa

Esta página reúne os **conceitos fundamentais** que podem ser cobrados na defesa individual, juntamente com respostas preparadas e referências ao código.

---

## 1. Por que apenas semáforos?

**Pergunta:** Por que o enunciado exige o uso exclusivo de semáforos?

**Resposta:**
Semáforos são a primitiva de sincronização **mais fundamental** e **mais expressiva**. A partir deles é possível construir todos os outros mecanismos (mutex, monitores, barreiras, variáveis de condição). Forçar o uso exclusivo de semáforos garante que entendemos o mecanismo em seu nível mais básico, sem depender de abstrações que escondem a lógica de sincronização.

**Implementação:**
Todo o sistema usa apenas `java.util.concurrent.Semaphore`. Nada de `synchronized`, `ReentrantLock`, `AtomicInteger`, `wait/notify` ou `volatile`.

---

## 2. Jantar dos Filósofos

**Pergunta:** Como vocês resolveram o problema do Jantar dos Filósofos?

**Resposta:**
Usamos **ordenação de recursos** (resource hierarchy). Cada funcionário, antes de pegar as duas ferramentas, compara seus IDs e **sempre pega a de menor ID primeiro**. Como existe uma ordem total entre as ferramentas, nenhum ciclo de espera pode se formar — ou seja, é **impossível** entrar em deadlock.

**Prova informal:** Se existisse um ciclo de espera `F0 → F1 → F2 → ... → Fn → F0`, então cada funcionário estaria esperando por uma ferramenta de ID maior que a que já possui. Mas isso implicaria que os IDs formam um ciclo crescente `id1 < id2 < ... < idn < id1`, o que é uma contradição.

**Código:** [src/fabrica/Funcionario.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/Funcionario.java)

```java
Ferramenta primeira, segunda;
if (ferramentaEsquerda.getId() < ferramentaDireita.getId()) {
    primeira = ferramentaEsquerda;
    segunda = ferramentaDireita;
} else {
    primeira = ferramentaDireita;
    segunda = ferramentaEsquerda;
}
primeira.pegar();
segunda.pegar();
```

---

## 3. Produtor-Consumidor / Buffer Circular

**Pergunta:** Como funciona o buffer circular das esteiras?

**Resposta:**
Usamos o padrão clássico de produtor-consumidor com 3 semáforos:

- **`vazio`** — contador de slots vazios (inicial = capacidade). Produtor espera aqui se o buffer está cheio.
- **`cheio`** — contador de slots ocupados (inicial = 0). Consumidor espera aqui se o buffer está vazio.
- **`mutex`** — exclusão mútua para manipular os ponteiros `inicio`/`fim` e o array.

**Invariante:** `vazio.permits + cheio.permits = capacidade`

A ordem de aquisição importa: **primeiro** o semáforo de recurso (`vazio` ou `cheio`), **depois** o mutex. Isso evita o deadlock clássico onde a thread trava o mutex mas fica esperando pelo recurso.

**Código:** [src/comum/EsteiraCircular.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/comum/EsteiraCircular.java)

---

## 4. Deadlock — Condições e Prevenção

**Pergunta:** Quais as 4 condições necessárias para deadlock e como vocês preveniram cada uma?

**Resposta:**

| Condição | O que é | Prevenção no projeto |
|---|---|---|
| **Exclusão mútua** | Recursos não podem ser compartilhados | Não prevenimos — ferramentas são inerentemente exclusivas |
| **Posse e espera** | Thread mantém recursos e espera outros | Não prevenimos diretamente |
| **Não-preempção** | Recursos não podem ser tomados à força | Não prevenimos — semáforos são voluntários |
| **Espera circular** | Ciclo de threads esperando umas pelas outras | **PREVENIMOS por ordenação total** dos recursos |

Basta quebrar **uma** das 4 condições. Quebramos a espera circular via ordenação.

---

## 5. Starvation

**Pergunta:** Como vocês evitam starvation (inanição)?

**Resposta:**
Todos os semáforos são criados com **`fairness = true`**:

```java
new Semaphore(n, true);
```

Isso força o uso de uma **fila FIFO**: a thread que espera há mais tempo é a próxima a receber a permissão. Assim, nenhum funcionário, loja ou cliente ficará indefinidamente sem progresso.

**Tradeoff:** Semáforos fair são levemente mais lentos, mas em um sistema concorrente correto a **justiça é essencial**.

---

## 6. Diferença entre Mutex e Semáforo Contador

**Pergunta:** Qual a diferença entre um mutex e um semáforo contador?

**Resposta:**

| | Mutex (Binário) | Semáforo Contador |
|---|---|---|
| Valor | 0 ou 1 | 0 a N |
| Uso | Exclusão mútua | Controle de recurso compartilhado |
| Exemplo no projeto | Proteção do contador de IDs | Estoque de 500 peças |

Um mutex é simplesmente um **semáforo binário** usado para seção crítica. Um semáforo contador pode permitir múltiplas threads simultâneas (até N).

---

## 7. Por que Fairness é Importante

**Pergunta:** O que aconteceria se não usássemos fairness?

**Resposta:**
Sem fairness, o semáforo do Java usa uma ordem não-determinística (geralmente LIFO ou barging). Isso pode fazer com que **uma thread que espera há muito tempo nunca seja acordada** se outras threads continuam chegando e pegando o recurso. Isso é **starvation**.

No nosso cenário, poderíamos ter um funcionário que nunca consegue pegar suas duas ferramentas porque os outros sempre as tomam primeiro.

---

## 8. Como as Lojas e Fábrica são "Remotas"

**Pergunta:** O sistema é realmente distribuído?

**Resposta:**
Sim. Cada entidade (fábrica, cada loja, clientes) roda em um **processo separado** — JVMs independentes. A comunicação ocorre **exclusivamente via Sockets TCP**. Não há memória compartilhada entre eles.

Para rodar em máquinas diferentes, basta alterar o valor de `HOST_FABRICA` em `Configuracao.java` e abrir as portas no firewall. O código não muda.

---

## 9. Controle de Fluxo (Backpressure)

**Pergunta:** O que acontece se a fábrica produz mais rápido do que as lojas consomem?

**Resposta:**
O sistema **naturalmente regula o ritmo** por meio dos buffers circulares:

1. Se a esteira da loja enche (10 veículos), o `SolicitadorVeiculos` bloqueia em `esteira.inserir()`.
2. Ele para de ler da fábrica, e a fábrica eventualmente bloqueia no socket send (TCP backpressure).
3. A thread `AtendenteLoja` na fábrica fica parada.
4. O semáforo `veiculosProntos` não é consumido, e permits se acumulam.
5. Eventualmente as esteiras das estações enchem (40 posições cada), e os funcionários bloqueiam em `esteira.inserir()`.
6. A produção pausa automaticamente até haver demanda.

Nenhuma lógica explícita de "pausar produção" é necessária. Os semáforos fazem isso naturalmente.

---

## 10. Handshake de ObjectStream

**Pergunta:** Por que usar `out.flush()` após criar o `ObjectOutputStream`?

**Resposta:**
Porque o `ObjectOutputStream` envia um **cabeçalho de stream** no construtor. Esse cabeçalho precisa chegar ao outro lado para que o `ObjectInputStream` possa ser construído (ele bloqueia lendo esse cabeçalho).

**Padrão seguro:**
```java
ObjectOutputStream out = new ObjectOutputStream(socket.getOutputStream());
out.flush();   // forca o cabecalho a sair
ObjectInputStream in = new ObjectInputStream(socket.getInputStream());
```

Se ambos os lados criarem `ObjectInputStream` primeiro, haverá **deadlock permanente**: cada lado espera pelo cabeçalho do outro.

---

## 11. Race Condition na Retirada de Veículos

**Pergunta:** Como vocês garantem que dois atendentes não retiram o mesmo veículo?

**Resposta:**
Usamos dois semáforos combinados:

1. **`veiculosProntos`** (contador global): ninguém passa sem uma permissão, e só há tantas permissões quanto veículos disponíveis.
2. **`mutexRetirada`** (mutex): garante que apenas um atendente por vez inspeciona as esteiras das estações.

```java
veiculosProntos.acquire();    // garante que ha pelo menos 1 veiculo
mutexRetirada.acquire();
for (estacao : estacoes) {
    v = estacao.getEsteira().tryRemover();
    if (v != null) break;
}
mutexRetirada.release();
```

O uso de `tryRemover()` (não-bloqueante) permite iterar pelas estações sem bloquear em uma esteira vazia.

---

## 12. Por que `setDaemon(true)`?

**Pergunta:** Por que as threads são daemon?

**Resposta:**
Threads daemon **não impedem a JVM de sair**. Quando a thread principal termina, a JVM encerra automaticamente, matando todas as daemon. Isso permite que o `Ctrl+C` na fábrica/loja encerre tudo limpamente sem precisar interromper explicitamente cada thread.

Threads não-daemon manteriam a JVM viva indefinidamente.

---

## 13. Semáforos Binários vs Mutex do Java

**Pergunta:** Qual a diferença entre `Semaphore(1)` e `synchronized`?

**Resposta:**

| | `Semaphore(1, true)` | `synchronized` |
|---|---|---|
| Tipo | Semáforo binário | Monitor Java |
| Reentrante | **Não** | Sim |
| Escopo | Métodos arbitrários | Blocos sintáticos |
| Fairness | Configurável | Não garantida |
| Interruptível | Sim | Não |
| Atravessa threads | Sim (liberável por outra thread) | Não |

A **não-reentrância** do semáforo é crucial entender: se uma thread chama `acquire()` duas vezes na mesma instância, ela **deadlocks consigo mesma**.

---

## 14. Como Funciona o Reabastecimento

**Pergunta:** Como o estoque é reabastecido?

**Resposta:**
Uma thread daemon `FornecedorPecas` executa em loop:

```java
while (!Thread.interrupted()) {
    Thread.sleep(50);
    estoque.reabastecer();
}
```

A cada 50ms, tenta reabastecer uma peça. Se o estoque já está no máximo (500), o `reabastecer()` simplesmente retorna sem fazer nada (verificação dentro do mutex).

Isso simula a chegada contínua de peças dos fornecedores, mantendo a produção alimentada.

---

## 15. Alternância de Cor e Tipo

**Pergunta:** Como garantem que cor alterna RGB e tipo alterna SUV/SEDAN?

**Resposta:**
No `GeradorVeiculo`, usamos o próprio ID (sequencial) módulo o número de opções:

```java
String cor = CORES[(id - 1) % 3];    // 0, 1, 2, 0, 1, 2, ...
String tipo = TIPOS[(id - 1) % 2];   // 0, 1, 0, 1, ...
```

Como o incremento do ID é protegido por mutex, a sequência é **estritamente sequencial** e a alternância é determinística, mesmo sob concorrência pesada.
