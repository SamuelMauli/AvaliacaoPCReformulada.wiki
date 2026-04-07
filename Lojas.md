# Lojas

As lojas são processos **remotos** (em relação à fábrica) que operam como **cliente** da fábrica e **servidor** dos clientes simultaneamente.

## Componentes

```
LOJA
├── EsteiraCircular (10 posições próprias)
├── SolicitadorVeiculos (thread — cliente da fábrica)
└── ServidorLoja (ServerSocket para clientes)
    └── AtendenteCliente (thread por conexão)
```

## Inicialização

Cada loja é iniciada como um processo independente:

```bash
java -cp bin loja.LojaMain 1    # Loja 1 na porta 6001
java -cp bin loja.LojaMain 2    # Loja 2 na porta 6002
java -cp bin loja.LojaMain 3    # Loja 3 na porta 6003
```

O `LojaMain` recebe o ID como argumento e deriva a porta a partir do array `Configuracao.PORTAS_LOJAS`.

## SolicitadorVeiculos

Arquivo: [src/loja/SolicitadorVeiculos.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/loja/SolicitadorVeiculos.java)

Thread que mantém uma **conexão persistente** com a fábrica e solicita veículos continuamente:

```java
Socket socket = new Socket("localhost", 5050);
ObjectOutputStream out = new ObjectOutputStream(socket.getOutputStream());
out.flush();
ObjectInputStream in = new ObjectInputStream(socket.getInputStream());

out.writeInt(lojaId);   // identifica a loja

while (true) {
    out.writeObject("SOLICITAR");
    out.flush();

    Veiculo v = (Veiculo) in.readObject();
    int posicao = esteira.inserir(v);   // pode bloquear se cheia

    out.writeInt(posicao);              // devolve posicao para log da fabrica
    out.flush();

    escreveLog(v);
}
```

### Fluxo

1. **Conecta** à fábrica (reconexão automática em caso de falha inicial)
2. **Envia** o ID da loja
3. **Loop infinito:**
   - Envia `"SOLICITAR"`
   - Recebe um `Veiculo`
   - Insere na esteira local (**bloqueia** se estiver cheia)
   - Envia a posição de volta para a fábrica
   - Escreve no log de recebimento

### Controle de Fluxo Natural

Quando a esteira da loja está cheia (10 veículos), `esteira.inserir(v)` bloqueia no semáforo `vazio`. Isso pausa a thread `SolicitadorVeiculos`, que não mais lê da fábrica. A fábrica eventualmente bloqueia no envio (TCP backpressure), diminuindo a pressão sobre a produção.

Ou seja, **o buffer naturalmente regula o ritmo** sem necessidade de lógica adicional.

## ServidorLoja e AtendenteCliente

Arquivo: [src/loja/ServidorLoja.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/loja/ServidorLoja.java)

```java
ServerSocket serverSocket = new ServerSocket(porta);
while (true) {
    Socket socket = serverSocket.accept();
    new AtendenteCliente(socket, lojaId, esteira, ...).start();
}
```

Um clássico servidor **thread-per-connection**: para cada cliente que conecta, um novo `AtendenteCliente` é criado.

### AtendenteCliente

Arquivo: [src/loja/AtendenteCliente.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/loja/AtendenteCliente.java)

```java
int clienteId = in.readInt();
String comando = (String) in.readObject();   // "COMPRAR"

Veiculo v = esteira.remover();   // pode bloquear se vazia

escreveLogVenda(v, clienteId);
out.writeObject(v);
out.flush();
socket.close();
```

Pontos importantes:
- `esteira.remover()` **bloqueia** se a esteira está vazia (semáforo `cheio` com 0 permits)
- O cliente fica esperando no socket enquanto a loja espera por um veículo
- Quando a fábrica entrega um veículo à loja, a loja insere na esteira, o que desbloqueia o atendente, que envia o veículo ao cliente

## Cadeia de Bloqueio (Backpressure)

Quando não há veículos disponíveis em lugar nenhum:

```
Cliente bloqueado no socket
    ↑
Atendente bloqueado em esteira.remover() (cheio = 0)
    ↑
Esteira da loja vazia
    ↑
Solicitador bloqueado aguardando Veiculo da fabrica
    ↑
Fabrica bloqueada em veiculosProntos.acquire() (= 0)
    ↑
Todas as esteiras de estacao vazias
    ↑
Funcionarios possivelmente bloqueados em:
    - ferramenta.pegar() (outro func. usando)
    - estoque.consumir() (sem pecas)
    - esteira.inserir() (esteira da estacao cheia)
```

Quando um veículo é produzido, essa cadeia se desfaz em cascata reversa até o cliente receber o veículo.

## Logs

Cada loja gera **dois arquivos de log** independentes:

- `log_loja_{id}_recebimento.txt` — veículos recebidos da fábrica
- `log_loja_{id}_venda.txt` — vendas aos clientes

Ver [[Logs]] para detalhes.
