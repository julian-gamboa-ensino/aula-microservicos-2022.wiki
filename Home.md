# Projeto Bancário: Gestão de Contas

## Visão Geral

Este projeto é um sistema de gestão de contas bancárias desenvolvido em Go, com foco em práticas de **Domain-Driven Design (DDD)**. Ele inclui funcionalidades para gerenciamento de contas, transações financeiras e controle concorrente de operações em um ambiente multiusuário.

## Principais Componentes

### 1. **Domínio**
   - **Conta**: A entidade principal do sistema, representando uma conta bancária com titular, saldo e operações financeiras.
     - Arquivo: `Conta.go`
   - **Dinheiro**: Uma estrutura que encapsula valores monetários e suas operações como somar e subtrair.
     - Arquivo: `Dinheiro.go`
   - **Conta Poupança**: Especialização da conta para uma poupança com características simplificadas.
     - Arquivo: `ContaPoupanca.go`

### 2. **Serviços**
   - **Criar Conta**: Um serviço responsável pela criação de novas contas e pela persistência delas no repositório.
     - Arquivo: `CriarContaService.go`

### 3. **Infraestrutura**
   - **Repositório em Memória**: Implementação de um repositório para armazenar as contas em memória durante a execução do sistema.
     - Arquivo: `RepositorioDeContasMemoria.go`

### 4. **Concorrência**
   - **Gerenciador de Concorrência**: Gerencia o acesso concorrente às contas, utilizando channels para controlar o bloqueio de operações.
     - Arquivo: `Conta.go`

### 5. **Eventos**
   - **Saldo Atualizado**: Evento que registra a atualização de saldo de uma conta.
     - Arquivo: `saldo_atualizado.go`

## Como Executar o Projeto

1. Clone o repositório:
   ```bash
   git clone https://github.com/julian-gamboa-ensino/aula-microservicos-2022.git
   ```
2. Navegue até o diretório do projeto:
   ```bash
   cd aula-microservicos-2022/bank
   ```
3. Execute o projeto:
   ```bash
   go run main.go
   ```

O projeto inicializa uma conta com saldo e simula operações concorrentes de depósito em vários "caixas".

