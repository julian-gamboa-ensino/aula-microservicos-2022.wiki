# Uso de Goroutines e Channels no Projeto

## Introdução

Neste projeto de gestão de contas bancárias, utilizamos **goroutines** e **channels** para gerenciar o acesso concorrente às contas. A seguir, vamos explicar o que são goroutines, como os channels funcionam, e como essas funcionalidades são aplicadas no código.

### Goroutines

Uma goroutine é uma função que é executada concorrentemente com outras funções no programa Go. Diferente de uma thread tradicional, goroutines são leves e gerenciadas pela runtime do Go, permitindo uma grande quantidade de tarefas concorrentes sem sobrecarregar o sistema.

No nosso código, utilizamos goroutines para simular múltiplos "caixas" realizando depósitos ao mesmo tempo.

**Exemplo no código** (`main.go`):
```go
var wg sync.WaitGroup
numCaixas := 5
wg.Add(numCaixas)

for i := 0; i < numCaixas; i++ {
    go func(idCaixa int) {
        defer wg.Done()
        // lógica de depósito
    }(i)
}

wg.Wait()
```
Aqui, criamos 5 goroutines (uma para cada "caixa") que realizam depósitos de forma simultânea. A função `go` é usada para iniciar cada goroutine, enquanto `WaitGroup` garante que o programa só termine quando todas as goroutines finalizarem.

### Channels

Os **channels** são utilizados para comunicação entre goroutines. No nosso projeto, eles garantem o controle de acesso concorrente às contas bancárias. Cada conta tem um channel associado, que funciona como um "sinal verde" para indicar se uma operação pode ser realizada ou não, evitando conflitos entre goroutines.

**Exemplo no código** (`Conta.go`):
```go
func (c *Conta) RealizarDeposito(valor Dinheiro.Dinheiro, acessoConta chan bool) error {
    acessoConta <- true                     // Solicita acesso à conta
    defer func() { acessoConta <- false }() // Libera o acesso ao final da função

    if valor.Valor <= 0 {
        return errors.New("valor do depósito deve ser maior que zero")
    }
    c.Saldo = c.Saldo.Somar(valor)
    return nil
}
```
Neste trecho, usamos o channel `acessoConta` para gerenciar o bloqueio enquanto uma operação de depósito está em andamento. Quando a goroutine termina de acessar a conta, o channel é liberado para que outras goroutines possam continuar suas operações.

### Controle de Concorrência

Para evitar conflitos, foi implementado um **Gerenciador de Concorrência** que controla o acesso às contas através de channels.

**Exemplo no código** (`Conta.go`):
```go
type GerenciadorConcorrencia struct {
    acessoContas map[string]chan bool
}

func NovoGerenciadorConcorrencia() *GerenciadorConcorrencia {
    return &GerenciadorConcorrencia{
        acessoContas: make(map[string]chan bool),
    }
}

func (g *GerenciadorConcorrencia) ObterAcessoConta(contaID string) chan bool {
    g.acessoContas[contaID] = make(chan bool, 1)
    return g.acessoContas[contaID]
}
```
O `GerenciadorConcorrencia` cria um channel bufferizado para cada conta, controlando quantas goroutines podem acessar uma conta ao mesmo tempo.

---

## Conclusão

Este projeto demonstra como utilizar **goroutines** e **channels** para implementar operações concorrentes de forma segura. A combinação dessas funcionalidades permite que múltiplas operações bancárias ocorram simultaneamente, sem risco de inconsistência de dados. No próximo tópico, veremos como testar e garantir o funcionamento correto dessas operações concorrentes.

