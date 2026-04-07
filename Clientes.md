# Clientes

Os clientes são representados por **20 threads** que executam em um processo separado. Cada cliente compra múltiplos veículos aleatoriamente de lojas escolhidas ao acaso.

## Componentes

```
CLIENTE
├── Cliente (thread)
└── Garagem (buffer de veículos comprados)
```

## Inicialização

```bash
java -cp bin cliente.ClienteMain
```

O `ClienteMain` cria e inicia 20 threads:

```java
Thread[] clientes = new Thread[20];
for (int i = 0; i < 20; i++) {
    clientes[i] = new Cliente(i);
    clientes[i].start();
    Thread.sleep(100);   // pequeno stagger
}

for (Thread c : clientes) {
    c.join();
}
```

## Thread Cliente

Arquivo: [src/cliente/Cliente.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/cliente/Cliente.java)

```java
public void run() {
    int numCompras = random.nextInt(4) + 2;   // entre 2 e 5 veiculos

    for (int i = 0; i < numCompras; i++) {
        Thread.sleep(random.nextInt(2500) + 500);   // delay aleatorio

        int lojaIndex = random.nextInt(3);           // loja aleatoria
        int porta = PORTAS_LOJAS[lojaIndex];

        Socket socket = new Socket("localhost", porta);
        ObjectOutputStream out = new ObjectOutputStream(socket.getOutputStream());
        out.flush();
        ObjectInputStream in = new ObjectInputStream(socket.getInputStream());

        out.writeInt(id);
        out.writeObject("COMPRAR");
        out.flush();

        Veiculo v = (Veiculo) in.readObject();   // pode bloquear
        garagem.guardar(v);

        socket.close();
    }

    garagem.listar(id);
}
```

### Comportamento

1. **Decide quantos comprar:** entre `MIN_COMPRAS` e `MAX_COMPRAS` (2 a 5)
2. Para cada compra:
   - Espera um tempo aleatório
   - Escolhe uma das 3 lojas aleatoriamente
   - Conecta ao socket da loja
   - Envia o ID e o comando `"COMPRAR"`
   - **Bloqueia** aguardando o veículo (pode demorar se a loja estiver vazia)
   - Guarda o veículo na garagem
   - Fecha a conexão
3. Após todas as compras, imprime o conteúdo da garagem

### Estado de Espera

Quando o cliente envia `"COMPRAR"` e a loja não tem veículos disponíveis:

- O `AtendenteCliente` na loja chama `esteira.remover()`, que bloqueia no semáforo `cheio`
- O cliente fica esperando a resposta do socket
- Quando a loja recebe um veículo da fábrica, ela o insere na esteira, o que desbloqueia o atendente
- O atendente envia o veículo pelo socket, desbloqueando o cliente

Isso é exatamente o "estado de espera" exigido pelo enunciado, sem necessidade de polling ou lógica complexa — é uma consequência natural do uso de semáforos bloqueantes.

## Garagem

Arquivo: [src/cliente/Garagem.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/cliente/Garagem.java)

```java
public class Garagem {
    private List<Veiculo> veiculos = new ArrayList<>();

    public void guardar(Veiculo v) { veiculos.add(v); }
    public int tamanho() { return veiculos.size(); }
    public void listar(int clienteId) { ... }
}
```

- Buffer de veículos comprados pelo cliente
- **Não precisa de sincronização**: cada cliente tem sua própria garagem e é acessada por uma única thread

## Escolha Aleatória de Loja

Conforme o enunciado, a escolha da loja é **aleatória a cada compra**:

```java
int lojaIndex = random.nextInt(Configuracao.NUM_LOJAS);
```

Isso significa que um mesmo cliente pode comprar na Loja 1, depois na Loja 3, depois na Loja 1 novamente. A distribuição estatística tende a ser uniforme ao longo de muitas compras.

## Finalização

Quando todos os 20 clientes terminam suas compras, a thread principal do `ClienteMain` (que fez `join()` em todas) imprime a mensagem de finalização. O processo dos clientes então encerra, mas a fábrica e as lojas continuam rodando (no script `executar.sh` elas são mortas em seguida).

## Saída Esperada

Exemplo real da execução:

```
[CLIENTE 0] Vai comprar 5 veiculos
[CLIENTE 0] Comprou veiculo 9 (AZUL SUV) na loja 2 [garagem: 1/5]
[CLIENTE 0] Comprou veiculo 42 (AZUL SEDAN) na loja 3 [garagem: 2/5]
[CLIENTE 0] Comprou veiculo 130 (VERMELHO SEDAN) na loja 1 [garagem: 3/5]
[CLIENTE 0] Comprou veiculo 161 (VERDE SUV) na loja 1 [garagem: 4/5]
[CLIENTE 0] Comprou veiculo 56 (VERDE SEDAN) na loja 2 [garagem: 5/5]
[CLIENTE 0] FINALIZADO - 5 veiculos na garagem:
  [CLIENTE 0] Garagem -> Veiculo[id=9, cor=AZUL, tipo=SUV, estacao=1, funcionario=2, posProducao=1]
  [CLIENTE 0] Garagem -> Veiculo[id=42, cor=AZUL, tipo=SEDAN, estacao=1, funcionario=0, posProducao=10]
  ...
```
