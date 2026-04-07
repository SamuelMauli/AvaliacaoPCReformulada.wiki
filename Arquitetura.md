# Arquitetura do Sistema

O sistema é **distribuído**, composto por **3 tipos de processos independentes** que se comunicam via Sockets TCP. Cada processo executa em sua própria JVM e pode rodar em máquinas diferentes.

## Diagrama Geral

```
         ┌──────────────────────────────────────┐
         │            FÁBRICA                   │
         │  ┌────────────────────────────────┐  │
         │  │  Fornecedor de Peças (thread)  │  │
         │  │              │                 │  │
         │  │              ▼                 │  │
         │  │  Estoque de Peças (500 un)     │  │
         │  │              │                 │  │
         │  │              ▼                 │  │
         │  │  Esteira de Abastecimento      │  │
         │  │      (5 simultâneos)           │  │
         │  │              │                 │  │
         │  │              ▼                 │  │
         │  │  ┌──────┐┌──────┐┌──────┐┌──────┐│  │
         │  │  │Est 0 ││Est 1 ││Est 2 ││Est 3 ││  │
         │  │  │5 fun ││5 fun ││5 fun ││5 fun ││  │
         │  │  │5 fer ││5 fer ││5 fer ││5 fer ││  │
         │  │  │40 vg ││40 vg ││40 vg ││40 vg ││  │
         │  │  └──────┘└──────┘└──────┘└──────┘│  │
         │  │              │                 │  │
         │  │              ▼                 │  │
         │  │    ServerSocket :5050          │  │
         │  └────────────────────────────────┘  │
         └────────────────┬─────────────────────┘
                          │ TCP
         ┌────────────────┼────────────────┐
         │                │                │
    ┌────▼────┐      ┌────▼────┐      ┌────▼────┐
    │ LOJA 1  │      │ LOJA 2  │      │ LOJA 3  │
    │Esteira  │      │Esteira  │      │Esteira  │
    │10 pos   │      │10 pos   │      │10 pos   │
    │:6001    │      │:6002    │      │:6003    │
    └────┬────┘      └────┬────┘      └────┬────┘
         │                │                │
         └────────────────┼────────────────┘
                          │ TCP
              ┌───────────▼───────────┐
              │   20 CLIENTES         │
              │   (1 thread cada)     │
              │   Escolha aleatória   │
              │   de loja por compra  │
              └───────────────────────┘
```

## Processos

### Processo 1: Fábrica
- **Comando:** `java -cp bin fabrica.FabricaMain`
- **Papel:** Servidor — produz veículos e atende solicitações das lojas
- **Porta:** 5050 (TCP)

### Processo 2: Lojas (3 instâncias)
- **Comando:** `java -cp bin loja.LojaMain <id>`
- **Papel:** Cliente da fábrica e servidor dos clientes
- **Portas:** 6001, 6002, 6003

### Processo 3: Clientes
- **Comando:** `java -cp bin cliente.ClienteMain`
- **Papel:** Cliente das lojas — 20 threads compradoras
- **Sem porta** (apenas conexões de saída)

## Fluxo de Dados

1. **Fornecedor → Estoque:** thread reabastece continuamente o estoque
2. **Funcionário → Esteira de Abastecimento:** adquire permissão para consumir peça
3. **Funcionário → Estoque de Peças:** consome 1 peça
4. **Funcionário → Ferramentas:** adquire ambas (esquerda e direita) com ordenação
5. **Funcionário → Esteira da Estação:** insere veículo produzido
6. **Fábrica → Loja:** envia veículo via socket (ObjectStream)
7. **Loja → Esteira da Loja:** insere veículo recebido
8. **Cliente → Loja:** solicita compra via socket
9. **Loja → Esteira da Loja:** remove veículo
10. **Loja → Cliente:** envia veículo via socket
11. **Cliente → Garagem:** armazena veículo

## Independência dos Processos

Cada processo possui seu próprio:
- Espaço de endereçamento (memória isolada)
- JVM e runtime
- Arquivos de log
- Semáforos locais (sincronização dentro do processo)

A comunicação entre processos ocorre **exclusivamente** por:
- **Sockets TCP** (streams de objetos serializados)

Isso atende ao requisito de entidades remotas e simula uma arquitetura distribuída real, podendo cada processo ser executado em máquinas distintas bastando ajustar o host na classe `Configuracao`.
