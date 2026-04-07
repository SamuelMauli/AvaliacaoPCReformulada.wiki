# Sistema de Produção e Comercialização de Veículos

Bem-vindo à wiki do projeto de **Programação Concorrente**.

Este sistema simula uma cadeia de produção e comercialização de veículos composta por uma **fábrica**, **lojas** e **clientes**, implementado em Java com arquitetura distribuída e sincronização exclusivamente por semáforos.

**Autores:** Luiz Athar, Pedro Rossi e Samuel Mauli

---

## Índice

### Fundamentos
- [[Arquitetura]] — Visão geral do sistema distribuído
- [[Sincronização com Semáforos|Sincronizacao-com-Semaforos]] — Por que apenas semáforos e como funcionam
- [[Esteiras Circulares|Esteiras-Circulares]] — Implementação do buffer circular
- [[Jantar dos Filósofos|Jantar-dos-Filosofos]] — Problema clássico aplicado às ferramentas

### Componentes
- [[Fábrica|Fabrica]] — Estoque, estações, funcionários e produção
- [[Lojas]] — Recebimento e venda de veículos
- [[Clientes]] — Threads compradoras e garagem

### Operação
- [[Comunicação por Sockets|Comunicacao-Sockets]] — Protocolo cliente-servidor
- [[Como Executar|Como-Executar]] — Compilação e execução
- [[Logs]] — Formato e conteúdo dos arquivos de log

### Defesa
- [[Conceitos para Defesa|Conceitos-para-Defesa]] — Perguntas conceituais e respostas

---

## Resumo Rápido

| Componente | Quantidade | Descrição |
|---|---|---|
| Fábrica | 1 processo | Servidor que produz veículos |
| Estações de produção | 4 | Cada uma com 5 funcionários e 5 ferramentas |
| Funcionários | 20 total | Filósofos adaptados, 1 thread cada |
| Estoque de peças | 500 unidades | Semáforo contador |
| Esteira de abastecimento | 5 simultâneos | Semáforo contador |
| Esteira por estação | 40 posições | Buffer circular |
| Lojas | 3 processos | Servidores para clientes |
| Esteira por loja | 10 posições | Buffer circular |
| Clientes | 20 threads | Compram aleatoriamente |