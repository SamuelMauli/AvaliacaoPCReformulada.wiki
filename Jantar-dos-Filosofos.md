# Jantar dos Filósofos (Adaptado às Ferramentas)

O clássico problema do **Jantar dos Filósofos** de Dijkstra foi adaptado ao contexto das estações de produção, onde **funcionários** substituem filósofos e **ferramentas** substituem garfos.

## O Problema Clássico

5 filósofos estão sentados em volta de uma mesa circular. Entre cada par de filósofos há um garfo. Para comer, um filósofo precisa pegar os **dois garfos adjacentes** (o da esquerda e o da direita). Depois de comer, ele devolve os garfos.

**Desafio:** implementar isso sem deadlock, sem starvation e permitindo o máximo de paralelismo.

## Adaptação ao Projeto

| Filósofos | → | Funcionários (5 por estação) |
|---|---|---|
| Garfos | → | Ferramentas (5 por estação) |
| Comer | → | Produzir um veículo |
| Pensar | → | Esperar entre produções |
| Mesa | → | Estação de produção |

```
        F0
   F4        F1
     \      /
      \    /
       ESTAÇÃO
      /    \
     /      \
   F3        F2

Entre cada par de funcionários há uma ferramenta.
```

## Mapeamento de Ferramentas

Para `N = 5` funcionários:

| Funcionário | Ferramenta Esquerda | Ferramenta Direita |
|---|---|---|
| 0 | Ferramenta 0 | Ferramenta 1 |
| 1 | Ferramenta 1 | Ferramenta 2 |
| 2 | Ferramenta 2 | Ferramenta 3 |
| 3 | Ferramenta 3 | Ferramenta 4 |
| 4 | Ferramenta 4 | Ferramenta 0 (volta) |

Cada ferramenta é **compartilhada entre dois funcionários vizinhos**.

## O Problema do Deadlock

Se todos os funcionários pegarem a ferramenta esquerda ao mesmo tempo:

```
F0 pega F0 (esquerda), espera F1 (direita)
F1 pega F1 (esquerda), espera F2 (direita)
F2 pega F2 (esquerda), espera F3 (direita)
F3 pega F3 (esquerda), espera F4 (direita)
F4 pega F4 (esquerda), espera F0 (direita)
```

→ **Espera circular = DEADLOCK**. Ninguém libera nada.

## Solução: Ordenação de Recursos

A técnica usada é **resource hierarchy** (hierarquia de recursos). Cada funcionário, antes de tentar pegar as duas ferramentas, decide qual pegar primeiro baseado no **ID da ferramenta**: sempre a de **menor ID primeiro**.

### Código em `Funcionario.java`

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

// ... produz o veiculo ...

segunda.soltar();
primeira.soltar();
```

### Por que isso evita deadlock?

Todos os funcionários (exceto o do "caso especial") pegam esquerda-depois-direita. Mas o funcionário **F4**, cujas ferramentas são **F4 (esquerda) e F0 (direita)**, terá:

- `esquerda.id = 4`, `direita.id = 0`
- Como `4 > 0`, ele pega **F0 primeiro** (direita), depois F4 (esquerda)

Isso **quebra a simetria circular**. A espera circular se torna impossível porque pelo menos um funcionário tem uma ordem de aquisição "invertida".

Formalmente: como existe uma **ordem total** nas ferramentas (pelo ID) e todo funcionário respeita essa ordem ao adquirir, não pode existir um ciclo de espera.

## Implementação da Ferramenta

```java
public class Ferramenta {
    private int id;
    private Semaphore semaforo;

    public Ferramenta(int id) {
        this.id = id;
        this.semaforo = new Semaphore(1, true);
    }

    public void pegar() throws InterruptedException {
        semaforo.acquire();
    }

    public void soltar() {
        semaforo.release();
    }

    public int getId() {
        return id;
    }
}
```

Cada ferramenta é um **semáforo binário** (capacidade 1), garantindo que apenas um funcionário a use por vez.

## Starvation

Com `fairness = true` no semáforo de cada ferramenta, a fila de espera é **FIFO**. Isso garante que um funcionário que espera há mais tempo será o próximo a pegar a ferramenta, evitando starvation.

## Fluxo Completo do Funcionário

```
┌─────────────────────────────────────┐
│  1. Entra na esteira de abastec.    │
│     (pega 1 permit de 5)            │
├─────────────────────────────────────┤
│  2. Consome 1 peça do estoque       │
│     (1 de 500)                      │
├─────────────────────────────────────┤
│  3. Libera esteira de abastec.      │
├─────────────────────────────────────┤
│  4. Pega ferramenta de menor ID     │
├─────────────────────────────────────┤
│  5. Pega ferramenta de maior ID     │
├─────────────────────────────────────┤
│  6. Produz o veículo (sleep)        │
├─────────────────────────────────────┤
│  7. Insere na esteira da estação    │
│     (pode bloquear se cheia)        │
├─────────────────────────────────────┤
│  8. Escreve log de produção         │
├─────────────────────────────────────┤
│  9. Libera veiculosProntos global   │
├─────────────────────────────────────┤
│ 10. Solta ferramenta de maior ID    │
├─────────────────────────────────────┤
│ 11. Solta ferramenta de menor ID    │
├─────────────────────────────────────┤
│ 12. Descanso aleatório (sleep)      │
└─────────────────────────────────────┘
                 ↓
               repete
```
