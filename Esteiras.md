# Esteiras Circulares (Buffer Circular)

A classe `EsteiraCircular` (em [src/comum/EsteiraCircular.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/comum/EsteiraCircular.java)) implementa o clássico **buffer circular** (também chamado de ring buffer) com sincronização por semáforos, seguindo o padrão **Produtor-Consumidor**.

## Estrutura Interna

```java
public class EsteiraCircular {
    private Veiculo[] buffer;   // array circular
    private int capacidade;     // tamanho fixo
    private int inicio;         // indice de leitura
    private int fim;            // indice de escrita
    private Semaphore vazio;    // slots vazios disponiveis
    private Semaphore cheio;    // slots ocupados disponiveis
    private Semaphore mutex;    // exclusao mutua no buffer
}
```

## Por que 3 semáforos?

O padrão clássico Produtor-Consumidor requer exatamente 3 semáforos:

| Semáforo | Valor Inicial | Função |
|---|---|---|
| `vazio` | `capacidade` | Conta slots livres. Produtor espera aqui se o buffer está cheio. |
| `cheio` | `0` | Conta slots ocupados. Consumidor espera aqui se o buffer está vazio. |
| `mutex` | `1` | Exclusão mútua para modificar os ponteiros `inicio`/`fim` e o array. |

**Invariante:** `vazio.permits + cheio.permits = capacidade`

## Operação de Inserção (Produtor)

```java
public int inserir(Veiculo v) throws InterruptedException {
    vazio.acquire();                      // espera se buffer cheio
    mutex.acquire();                      // entra na secao critica
    int posicao = fim;
    buffer[fim] = v;
    fim = (fim + 1) % capacidade;         // avanca circularmente
    mutex.release();                      // sai da secao critica
    cheio.release();                      // sinaliza que ha 1 item
    return posicao;
}
```

**Ordem dos semáforos importa:**
- `vazio.acquire()` **antes** de `mutex.acquire()` → evita deadlock (imagine duas threads que pegam o mutex primeiro e depois não conseguem mais avançar)
- `mutex.release()` **antes** de `cheio.release()` → libera o mutex o mais cedo possível para aumentar o paralelismo

## Operação de Remoção (Consumidor)

```java
public Veiculo remover() throws InterruptedException {
    cheio.acquire();                      // espera se buffer vazio
    mutex.acquire();
    Veiculo v = buffer[inicio];
    buffer[inicio] = null;
    inicio = (inicio + 1) % capacidade;
    mutex.release();
    vazio.release();                      // sinaliza que ha 1 slot livre
    return v;
}
```

Simétrica à inserção.

## Operação Não-Bloqueante

```java
public Veiculo tryRemover() {
    if (!cheio.tryAcquire()) {
        return null;                      // buffer vazio, nao bloqueia
    }
    // resto igual ao remover()
}
```

Usado pela `AtendenteLoja` na fábrica para iterar por todas as esteiras das estações sem bloquear em uma esteira vazia.

## Comportamento Circular

```
capacidade = 5

Inicial:  [ _ , _ , _ , _ , _ ]   inicio=0, fim=0
Inserir A: [ A , _ , _ , _ , _ ]   inicio=0, fim=1
Inserir B: [ A , B , _ , _ , _ ]   inicio=0, fim=2
Inserir C: [ A , B , C , _ , _ ]   inicio=0, fim=3
Remover:   [ _ , B , C , _ , _ ]   inicio=1, fim=3  (retorna A)
Inserir D: [ _ , B , C , D , _ ]   inicio=1, fim=4
Inserir E: [ _ , B , C , D , E ]   inicio=1, fim=0  (volta ao inicio)
Inserir F: [ F , B , C , D , E ]   inicio=1, fim=1  (fim alcanca inicio)
```

Quando `fim == inicio` o significado depende do contexto:
- Se acabou de ser inserido: está **cheio**
- Se acabou de ser removido: está **vazio**

Os semáforos `vazio` e `cheio` desambiguam isso automaticamente.

## Uso no Projeto

| Instância | Capacidade | Produtor | Consumidor |
|---|---|---|---|
| Esteira da Estação 0-3 | 40 | Funcionários (5 por estação) | `AtendenteLoja` da fábrica |
| Esteira da Loja 1-3 | 10 | `SolicitadorVeiculos` | `AtendenteCliente` |

## Retornando a Posição

O método `inserir()` retorna `int posicao` — o índice onde o veículo foi colocado. Isso é usado para gerar o **log de produção** (posição na esteira da estação) e o **log de recebimento** (posição na esteira da loja), conforme exige o enunciado.

## Garantias

- **Thread-safe:** múltiplas threads podem inserir e remover simultaneamente
- **Sem perda de dados:** todo veículo inserido é eventualmente removido (desde que haja consumidores)
- **Sem duplicação:** um veículo é removido por exatamente um consumidor
- **Bloqueio correto:** produtor bloqueia em buffer cheio, consumidor bloqueia em buffer vazio
- **Sem deadlock:** a ordem de aquisição dos semáforos é consistente
