# Como Executar

## Pré-requisitos

- **Java JDK 8+** (testado com OpenJDK 17)
- **Bash** (para os scripts — Linux/macOS/WSL)
- Portas livres: **5050, 6001, 6002, 6003**

## Compilação

```bash
bash compilar.sh
```

O script:
1. Remove o diretório `bin/` antigo
2. Cria um novo `bin/`
3. Compila todos os `.java` em todos os pacotes
4. Reporta sucesso ou erro

### Compilação manual (equivalente)

```bash
mkdir -p bin
javac -d bin src/comum/*.java src/fabrica/*.java src/loja/*.java src/cliente/*.java
```

## Execução Rápida (tudo em um terminal)

```bash
bash executar.sh
```

O script:
1. Remove logs antigos
2. Inicia a fábrica em background
3. Aguarda 3 segundos
4. Inicia as 3 lojas em background
5. Aguarda 3 segundos
6. Inicia os clientes em foreground
7. Quando os clientes finalizam, mata todos os processos de fundo
8. Lista os arquivos de log gerados

Ideal para **testes rápidos e demonstrações automatizadas**.

## Execução em Terminais Separados (recomendado para demo)

Para visualizar o funcionamento de cada componente separadamente, use 5 terminais:

### Terminal 1 — Fábrica
```bash
java -cp bin fabrica.FabricaMain
```

Saída esperada:
```
========================================
   FABRICA DE VEICULOS - INICIANDO
========================================
[FABRICA] Fornecedor de pecas ativo
[FABRICA] Estacao 0 ativa com 5 funcionarios
[FABRICA] Estacao 1 ativa com 5 funcionarios
[FABRICA] Estacao 2 ativa com 5 funcionarios
[FABRICA] Estacao 3 ativa com 5 funcionarios
[FABRICA] Aguardando conexoes de lojas na porta 5050
[FABRICA] Servidor iniciado na porta 5050
[FABRICA] Veiculo 1 produzido - Estacao 3 Func 0 Pos 0
...
```

### Terminal 2 — Loja 1
```bash
java -cp bin loja.LojaMain 1
```

### Terminal 3 — Loja 2
```bash
java -cp bin loja.LojaMain 2
```

### Terminal 4 — Loja 3
```bash
java -cp bin loja.LojaMain 3
```

### Terminal 5 — Clientes
```bash
java -cp bin cliente.ClienteMain
```

> **Importante:** Iniciar nesta ordem (fábrica → lojas → clientes). Caso contrário, as lojas ficarão em estado de retry aguardando a fábrica, e os clientes encontrarão erros de conexão.

## Configuração

Todas as constantes estão em [src/comum/Configuracao.java](https://github.com/SamuelMauli/AvaliacaoPCReformulada/blob/master/src/comum/Configuracao.java):

```java
public class Configuracao {
    public static final int PORTA_FABRICA = 5050;
    public static final int[] PORTAS_LOJAS = {6001, 6002, 6003};
    public static final int CAPACIDADE_ESTOQUE = 500;
    public static final int CAPACIDADE_ESTEIRA_ABASTECIMENTO = 5;
    public static final int NUM_ESTACOES = 4;
    public static final int FUNCIONARIOS_POR_ESTACAO = 5;
    public static final int CAPACIDADE_ESTEIRA_ESTACAO = 40;
    public static final int NUM_LOJAS = 3;
    public static final int CAPACIDADE_ESTEIRA_LOJA = 10;
    public static final int NUM_CLIENTES = 20;
    public static final int MIN_COMPRAS = 2;
    public static final int MAX_COMPRAS = 5;
    public static final String HOST_FABRICA = "localhost";
}
```

Para rodar em **máquinas diferentes**, altere `HOST_FABRICA` e `localhost` nos clientes para o IP da fábrica, e recompile.

## Encerramento

- **Execução via `executar.sh`:** encerramento automático quando os clientes terminam
- **Execução manual:** `Ctrl+C` em cada terminal (threads são daemon, então a JVM sai limpamente)
- **Forçar:** `pkill -f "java.*fabrica\|java.*loja\|java.*cliente"`

## Problemas Comuns

### "Address already in use"

```bash
lsof -ti:5050,6001,6002,6003 | xargs kill -9
```

Ou mude as portas em `Configuracao.java`.

### "Connection refused" nas lojas

A fábrica não subiu ainda. Aguarde alguns segundos ou verifique se a fábrica está rodando.

### Clientes travados

Os clientes ficam **em estado de espera** se as lojas estiverem vazias. Isso é comportamento esperado — eles desbloqueiam assim que veículos chegam. Se nenhum veículo está sendo produzido, verifique se a fábrica está rodando corretamente.
