# Comunicação por Sockets

A comunicação entre os 3 tipos de processos (fábrica, lojas, clientes) é feita via **Sockets TCP** usando streams de objetos serializados (`ObjectInputStream` / `ObjectOutputStream`).

## Mapa de Conexões

```
┌──────────┐
│ Clientes │────────┐
└──────────┘        │
                    │ Cada cliente conecta em uma
                    │ loja aleatória por compra
                    ▼
          ┌────────────────┐
          │  Loja :6001    │
          │  Loja :6002    │
          │  Loja :6003    │
          └────────────────┘
                    │
                    │ Cada loja mantém uma conexão
                    │ persistente com a fábrica
                    ▼
          ┌────────────────┐
          │  Fábrica :5050 │
          └────────────────┘
```

## Modelo de Conexões

### Fábrica ← Lojas (persistente)

- **Tipo:** Long-lived
- **Iniciado por:** Loja (na inicialização)
- **Duração:** Vida toda da loja
- **Uso:** Solicitações contínuas de veículos

### Lojas ← Clientes (efêmeras)

- **Tipo:** Short-lived (uma por compra)
- **Iniciado por:** Cliente
- **Duração:** Uma única transação de compra
- **Uso:** Um cliente por conexão, uma compra por conexão

Isso simplifica a lógica: a conexão serve apenas para uma compra e depois é fechada.

## Protocolo Fábrica ↔ Loja

### Handshake

```
Loja:    new Socket(host, 5050)
Loja:    new ObjectOutputStream; flush()
Loja:    new ObjectInputStream
Loja:    writeInt(lojaId)
Loja:    flush()

Fábrica: serverSocket.accept()
Fábrica: new ObjectOutputStream; flush()
Fábrica: new ObjectInputStream
Fábrica: int lojaId = readInt()
```

### Loop de Mensagens

Repete enquanto a loja estiver ativa:

```
Loja    →  Fábrica:  "SOLICITAR"      (String)
Loja    ←  Fábrica:  Veiculo v        (objeto serializado)
Loja    →  Fábrica:  posicaoLoja      (int — posicao na esteira da loja)
```

A fábrica usa essa posição de volta para completar o **log de venda para loja**, que precisa conter "Posição na esteira da loja onde o veículo foi inserido" conforme o enunciado.

## Protocolo Cliente ↔ Loja

### Handshake + Compra (uma única transação)

```
Cliente: new Socket(host, portaLoja)
Cliente: new ObjectOutputStream; flush()
Cliente: new ObjectInputStream
Cliente: writeInt(clienteId)
Cliente: writeObject("COMPRAR")
Cliente: flush()

Loja:    serverSocket.accept()
Loja:    new ObjectOutputStream; flush()
Loja:    new ObjectInputStream
Loja:    int clienteId = readInt()
Loja:    String cmd = readObject()

Loja:    esteira.remover()            (BLOQUEIA se vazia)
Loja:    writeObject(v); flush()

Cliente: Veiculo v = readObject()
Cliente: garagem.guardar(v)
Cliente: socket.close()
```

## Cuidado com o Handshake dos Streams

`ObjectOutputStream` envia um **cabeçalho de stream** na sua construção. `ObjectInputStream` **bloqueia** até receber esse cabeçalho. Se ambos os lados tentarem criar `ObjectInputStream` primeiro, haverá **deadlock** permanente.

### Padrão seguro usado no projeto

```java
ObjectOutputStream out = new ObjectOutputStream(socket.getOutputStream());
out.flush();   // GARANTE que o cabeçalho vai ser enviado
ObjectInputStream in = new ObjectInputStream(socket.getInputStream());
```

**Ordem correta:**
1. Cria o `ObjectOutputStream` (escreve o cabeçalho no buffer)
2. **Flush** (força o cabeçalho a sair pela rede)
3. Cria o `ObjectInputStream` (pode agora receber o cabeçalho do outro lado)

Ambos os lados seguem esse padrão, então ambos enviam o cabeçalho antes de tentar ler, evitando o deadlock.

## Serialização

`Veiculo` implementa `java.io.Serializable`:

```java
public class Veiculo implements Serializable {
    private static final long serialVersionUID = 1L;
    private int id;
    private String cor;
    private String tipo;
    // ...
}
```

Ao enviar `out.writeObject(v)`, a JVM serializa o objeto inteiro (incluindo campos privados) em bytes que trafegam pelo socket. O receptor deserializa com `readObject()`.

## Reset do Stream

Para evitar que o `ObjectOutputStream` mantenha cache de objetos já enviados (que poderia causar problemas ao modificá-los no futuro), é feito um `out.reset()` após envios importantes:

```java
out.writeObject(v);
out.flush();
out.reset();
```

Isso limpa o cache interno de handles e garante que versões atualizadas de objetos sejam enviadas corretamente.

## Robustez

- **Reconexão:** o `SolicitadorVeiculos` tenta reconectar se a fábrica não estiver disponível
- **Timeout de tentativas:** o cliente tenta até 10 vezes antes de desistir de uma loja específica
- **Exceções tratadas:** `IOException`, `ClassNotFoundException` e `InterruptedException` são capturadas e logadas sem derrubar todo o processo
