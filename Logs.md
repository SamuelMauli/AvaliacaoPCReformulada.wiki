# Logs

O sistema gera **8 arquivos de log** distintos durante a execução, cobrindo toda a cadeia de produção, venda e compra de veículos.

## Arquivos Gerados

| Arquivo | Gerado por | Descrição |
|---|---|---|
| `log_producao.txt` | Fábrica | Todos os veículos produzidos |
| `log_venda_loja.txt` | Fábrica | Vendas da fábrica para as lojas |
| `log_loja_1_recebimento.txt` | Loja 1 | Veículos recebidos da fábrica |
| `log_loja_1_venda.txt` | Loja 1 | Vendas a clientes |
| `log_loja_2_recebimento.txt` | Loja 2 | Veículos recebidos da fábrica |
| `log_loja_2_venda.txt` | Loja 2 | Vendas a clientes |
| `log_loja_3_recebimento.txt` | Loja 3 | Veículos recebidos da fábrica |
| `log_loja_3_venda.txt` | Loja 3 | Vendas a clientes |

## 1. Log de Produção

**Arquivo:** `log_producao.txt`
**Gerado por:** `Funcionario.java` após inserir um veículo na esteira

**Campos (conforme enunciado):**
- ID do veículo (sequencial)
- Cor (alternando RGB)
- Tipo (alternando SUV/SEDAN)
- ID da estação produtora
- ID do funcionário responsável
- Posição na esteira no momento da produção

**Exemplo:**
```
PRODUCAO | Veiculo ID: 1 | Cor: VERMELHO | Tipo: SUV | Estacao: 3 | Funcionario: 0 | Posicao Esteira: 0
PRODUCAO | Veiculo ID: 2 | Cor: VERDE | Tipo: SEDAN | Estacao: 1 | Funcionario: 0 | Posicao Esteira: 0
PRODUCAO | Veiculo ID: 3 | Cor: AZUL | Tipo: SUV | Estacao: 2 | Funcionario: 2 | Posicao Esteira: 0
PRODUCAO | Veiculo ID: 4 | Cor: VERMELHO | Tipo: SEDAN | Estacao: 0 | Funcionario: 0 | Posicao Esteira: 0
```

## 2. Log de Venda para Loja

**Arquivo:** `log_venda_loja.txt`
**Gerado por:** `AtendenteLoja.java` na fábrica, após receber a posição de volta da loja

**Campos (conforme enunciado):**
- Todas as informações do log de produção
- ID da loja compradora
- Posição na esteira da loja onde o veículo foi inserido

**Exemplo:**
```
VENDA LOJA | Veiculo ID: 4 | Cor: VERMELHO | Tipo: SEDAN | Estacao: 0 | Funcionario: 0 | Pos Producao: 0 | Loja: 1 | Pos Esteira Loja: 0
VENDA LOJA | Veiculo ID: 8 | Cor: VERDE | Tipo: SEDAN | Estacao: 0 | Funcionario: 2 | Pos Producao: 1 | Loja: 2 | Pos Esteira Loja: 0
VENDA LOJA | Veiculo ID: 11 | Cor: VERDE | Tipo: SUV | Estacao: 0 | Funcionario: 4 | Pos Producao: 2 | Loja: 3 | Pos Esteira Loja: 0
```

> **Detalhe importante:** para a fábrica saber a "posição na esteira da loja", a loja **envia de volta** essa posição após inserir o veículo. Isso é feito no protocolo de comunicação fábrica↔loja.

## 3. Log de Recebimento (por loja)

**Arquivo:** `log_loja_{id}_recebimento.txt`
**Gerado por:** `SolicitadorVeiculos.java`

**Campos (similar ao log da fábrica):**
- ID, cor, tipo, estação, funcionário, posição de produção
- ID da loja
- Posição na esteira da loja

**Exemplo:**
```
RECEBIMENTO | Veiculo ID: 4 | Cor: VERMELHO | Tipo: SEDAN | Estacao: 0 | Funcionario: 0 | Pos Producao: 0 | Loja: 1 | Pos Esteira Loja: 0
RECEBIMENTO | Veiculo ID: 21 | Cor: AZUL | Tipo: SUV | Estacao: 0 | Funcionario: 2 | Pos Producao: 6 | Loja: 1 | Pos Esteira Loja: 1
```

## 4. Log de Venda ao Cliente (por loja)

**Arquivo:** `log_loja_{id}_venda.txt`
**Gerado por:** `AtendenteCliente.java`

**Campos:**
- Toda a cadeia produtiva do veículo
- ID da loja
- ID do cliente comprador

**Exemplo:**
```
VENDA CLIENTE | Veiculo ID: 8 | Cor: VERDE | Tipo: SEDAN | Estacao: 0 | Funcionario: 2 | Pos Producao: 1 | Loja: 2 | Pos Esteira Loja: 0 | Cliente: 6
VENDA CLIENTE | Veiculo ID: 15 | Cor: AZUL | Tipo: SUV | Estacao: 0 | Funcionario: 1 | Pos Producao: 3 | Loja: 2 | Pos Esteira Loja: 1 | Cliente: 16
```

## Cadeia de Rastreabilidade

Um único veículo passa por **4 logs** diferentes durante sua vida:

```
Veiculo #8:
    log_producao.txt          → Estacao 0, Func 2, Pos 1
    log_venda_loja.txt        → Loja 2, Pos Loja 0
    log_loja_2_recebimento    → Recebido na Loja 2, Pos 0
    log_loja_2_venda          → Vendido ao Cliente 6
```

Isso permite **rastrear qualquer veículo** desde sua produção até sua posse final, satisfazendo o requisito:

> "Ao comprar um veículo, a loja recebe todos os dados da cadeia produtiva."

## Thread Safety dos Logs

Cada arquivo de log é protegido por um **semáforo mutex binário**:

```java
mutexLog.acquire();
log.println("...");
log.flush();
mutexLog.release();
```

Isso garante que múltiplas threads (funcionários escrevendo no mesmo log, atendentes escrevendo no log de vendas, etc) não corrompam o arquivo nem intercalem linhas.

## Flush Imediato

Os `PrintWriter` são criados com `autoFlush = true` e também chamam `.flush()` explicitamente após cada escrita. Isso garante que os logs apareçam no arquivo **imediatamente**, mesmo se o processo for interrompido.

```java
new PrintWriter(new FileWriter("log_producao.txt"), true);
```

## Análise dos Logs

```bash
# Contar veículos produzidos
wc -l log_producao.txt

# Ver quais veículos foram para a Loja 1
grep "Loja: 1" log_venda_loja.txt

# Ver quais veículos o Cliente 5 comprou
grep "Cliente: 5" log_loja_*_venda.txt

# Verificar se há veículos "perdidos" (produzidos mas não vendidos)
diff <(awk -F'|' '{print $2}' log_producao.txt | sort) \
     <(awk -F'|' '{print $2}' log_venda_loja.txt | sort)
```
