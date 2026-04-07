# Sincronização com Semáforos

O sistema utiliza **exclusivamente semáforos** (`java.util.concurrent.Semaphore`) para toda a sincronização. Não há uso de:

- `synchronized` (monitores Java)
- `ReentrantLock` ou `Lock`
- `AtomicInteger` / classes atômicas
- `wait()` / `notify()`
- `volatile` (como mecanismo de sincronização)

## Por que apenas semáforos?

Semáforos são a primitiva de sincronização mais fundamental e expressiva. Com apenas semáforos é possível implementar:

- **Exclusão mútua** (mutex) — semáforo binário
- **Contagem de recursos** — semáforo contador
- **Sinalização entre threads** — semáforo usado como evento
- **Rendezvous** — duas threads se encontram em um ponto
- **Padrão produtor-consumidor** — `vazio` + `cheio` + `mutex`

## Tipos de Uso no Projeto

### 1. Mutex (semáforo binário)

```java
Semaphore mutex = new Semaphore(1, true);

mutex.acquire();
// secao critica
mutex.release();
```

**Onde é usado:**
- Proteção do contador de IDs no `GeradorVeiculo`
- Proteção do estado interno do `EstoquePecas`
- Proteção do buffer nas `EsteiraCircular`
- Proteção dos arquivos de log
- Proteção da lógica de retirada de veículos pelo `AtendenteLoja`

### 2. Semáforo Contador

```java
Semaphore pecasDisponiveis = new Semaphore(500, true);

pecasDisponiveis.acquire();  // consome 1 peca
pecasDisponiveis.release();  // repoe 1 peca
```

**Onde é usado:**
- `EstoquePecas`: contador de peças (0 a 500)
- `EsteiraAbastecimento`: 5 permissões simultâneas
- `EsteiraCircular.vazio`: slots vazios no buffer
- `EsteiraCircular.cheio`: slots ocupados no buffer
- `veiculosProntos` global da fábrica: veículos disponíveis para as lojas

### 3. Semáforo como Ferramenta (Jantar dos Filósofos)

```java
public class Ferramenta {
    private Semaphore semaforo = new Semaphore(1, true);

    public void pegar() throws InterruptedException {
        semaforo.acquire();
    }

    public void soltar() {
        semaforo.release();
    }
}
```

Cada ferramenta é um semáforo binário independente. Ver [[Jantar dos Filósofos|Jantar-dos-Filosofos]].

## Fairness (Justiça)

Todos os semáforos são criados com `fairness = true`:

```java
new Semaphore(n, true);
```

**Motivo:** Evitar **starvation** (inanição). Quando `fairness = true`, o semáforo usa uma fila FIFO: a thread que espera há mais tempo é a próxima a receber a permissão. Isso garante que nenhum funcionário, loja ou cliente ficará indefinidamente sem progresso.

**Tradeoff:** Semáforos fair são um pouco mais lentos que os não-fair, mas em um sistema educacional de concorrência a justiça é mais importante que performance bruta.

## Invariantes Mantidas

### Estoque de Peças
- `pecasDisponiveis.availablePermits() == quantidade`
- Sempre ≤ 500, sempre ≥ 0

### Esteira Circular
- `vazio.availablePermits() + cheio.availablePermits() == capacidade`
- Acesso ao buffer sempre protegido por `mutex`

### Ferramentas
- No máximo 1 funcionário por ferramenta
- Ordenação de recursos previne espera circular

## Deadlock e Starvation

| Problema | Prevenção |
|---|---|
| **Deadlock** nas ferramentas | Ordenação total: sempre pegar ferramenta de menor ID primeiro |
| **Deadlock** nos logs | Mutex de escopo pequeno, sempre liberado no mesmo fluxo |
| **Starvation** nos semáforos | `fairness = true` em todos |
| **Race condition** no contador de IDs | Mutex no `GeradorVeiculo` |
| **Race condition** nas esteiras | Mutex interno da `EsteiraCircular` |

## Exemplo Completo: Consumir Peça

```java
public void consumir() throws InterruptedException {
    pecasDisponiveis.acquire();  // espera se nao houver peca
    mutex.acquire();             // protege o contador
    quantidade--;
    mutex.release();
}
```

Três semáforos envolvidos nessa pequena operação:
1. `pecasDisponiveis` — controle de recurso (espera se vazio)
2. `mutex` — exclusão mútua do contador
3. (Implícito) o semáforo que a thread chamadora acabou de adquirir na esteira de abastecimento
