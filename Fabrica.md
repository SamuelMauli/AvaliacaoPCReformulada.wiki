# Fábrica

A fábrica é o **servidor central** do sistema. É responsável por produzir veículos e atender as solicitações das lojas.

## Componentes

```
FÁBRICA
├── EstoquePecas (500 unidades)
├── EsteiraAbastecimento (5 simultâneos)
├── FornecedorPecas (thread reabastecedora)
├── GeradorVeiculo (IDs sequenciais)
├── 4× EstacaoProducao
│   ├── 5× Ferramenta (semáforo binário)
│   ├── 5× Funcionario (thread)
│   └── EsteiraCircular (40 posições)
├── ServidorFabrica (ServerSocket :5050)
└── AtendenteLoja (thread por conexão)
```

## Estoque de Peças

Arquivo: [src/fabrica/EstoquePecas.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/EstoquePecas.java)

```java
public class EstoquePecas {
    private Semaphore pecasDisponiveis;  // semaforo contador (max 500)
    private Semaphore mutex;              // protege quantidade
    private int quantidade;
    private int capacidade;
}
```

- **Capacidade máxima:** 500 unidades
- **Valor inicial:** 500 (começa cheio)
- **Operação `consumir()`:** decrementa (bloqueia se 0)
- **Operação `reabastecer()`:** incrementa (ignora se já está cheio)

## Fornecedor de Peças

Arquivo: [src/fabrica/FornecedorPecas.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/FornecedorPecas.java)

Thread daemon que reabastece o estoque continuamente:

```java
while (!Thread.interrupted()) {
    Thread.sleep(50);              // 50ms entre reabastecimentos
    estoque.reabastecer();
}
```

Isso simula a chegada contínua de peças dos fornecedores externos, mantendo a linha de produção alimentada.

## Esteira de Abastecimento

Arquivo: [src/fabrica/EsteiraAbastecimento.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/EsteiraAbastecimento.java)

```java
public class EsteiraAbastecimento {
    private Semaphore permissoes = new Semaphore(5, true);

    public void solicitar() { permissoes.acquire(); }
    public void liberar()   { permissoes.release(); }
}
```

É um **semáforo contador** puro, com 5 permits. Limita a no máximo 5 funcionários obtendo peças simultaneamente, conforme o requisito.

## Gerador de Veículos

Arquivo: [src/fabrica/GeradorVeiculo.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/GeradorVeiculo.java)

Gera veículos com IDs únicos e atributos alternados:

```java
public Veiculo gerar(int estacaoId, int funcionarioId) {
    mutex.acquire();
    int id = proximoId++;
    String cor = CORES[(id - 1) % 3];      // VERMELHO, VERDE, AZUL
    String tipo = TIPOS[(id - 1) % 2];     // SUV, SEDAN
    mutex.release();
    return new Veiculo(id, cor, tipo, estacaoId, funcionarioId);
}
```

| ID | Cor | Tipo |
|---|---|---|
| 1 | VERMELHO | SUV |
| 2 | VERDE | SEDAN |
| 3 | AZUL | SUV |
| 4 | VERMELHO | SEDAN |
| 5 | VERDE | SUV |
| 6 | AZUL | SEDAN |
| ... | ... | ... |

A alternância de cor (ciclo de 3) e tipo (ciclo de 2) gera todas as combinações ao longo do tempo.

## Estação de Produção

Arquivo: [src/fabrica/EstacaoProducao.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/fabrica/EstacaoProducao.java)

Cada estação é composta por:
- **1 esteira circular** de 40 posições
- **5 ferramentas** numeradas de 0 a 4
- **5 funcionários** dispostos circularmente

```java
for (int i = 0; i < 5; i++) {
    ferramentas[i] = new Ferramenta(i);
}

for (int i = 0; i < 5; i++) {
    Ferramenta esquerda = ferramentas[i];
    Ferramenta direita = ferramentas[(i + 1) % 5];
    funcionarios[i] = new Funcionario(i, estacaoId, esquerda, direita, ...);
}
```

A expressão `(i + 1) % 5` implementa a **circularidade**: o funcionário 4 compartilha a ferramenta 0 com o funcionário 0.

## Dispatcher Global (Retirada de Veículos)

Quando uma loja solicita um veículo, um `AtendenteLoja` precisa:
1. Esperar até haver veículos disponíveis
2. Escolher de qual estação retirar

Isso é feito com dois semáforos globais:

```java
Semaphore veiculosProntos = new Semaphore(0, true);  // contador global
Semaphore mutexRetirada = new Semaphore(1, true);    // exclusao mutua
```

### Quando um funcionário produz:
```java
esteira.inserir(v);
veiculosProntos.release();   // sinaliza haver mais 1 disponivel
```

### Quando um atendente precisa:
```java
veiculosProntos.acquire();   // espera se nao ha veiculos
mutexRetirada.acquire();
for (EstacaoProducao estacao : estacoes) {
    v = estacao.getEsteira().tryRemover();
    if (v != null) break;
}
mutexRetirada.release();
```

O `tryRemover()` permite iterar sem bloquear em uma estação vazia. O `mutexRetirada` garante que dois atendentes não peguem o mesmo veículo simultaneamente.

## Fluxo de Atendimento à Loja

```
Loja                    Fábrica (AtendenteLoja)
 │                               │
 │───── SOLICITAR ───────────────→
 │                               │
 │                          acquire(veiculosProntos)
 │                          acquire(mutexRetirada)
 │                          tryRemover() em cada estacao
 │                          release(mutexRetirada)
 │                               │
 │←──── Veiculo v ───────────────│
 │                               │
 │  insere na esteira da loja    │
 │  posicao = 3                  │
 │                               │
 │───── 3 ───────────────────────→
 │                               │
 │                          escreve log_venda_loja.txt
```
