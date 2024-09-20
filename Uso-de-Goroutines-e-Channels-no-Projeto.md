## Uso de Goroutines e Channels no Projeto Bancário

**Introdução**

Este projeto demonstra como utilizar goroutines e channels em Go para gerenciar o acesso concorrente a recursos compartilhados, simulando um sistema bancário simplificado com múltiplos caixas realizando operações simultâneas.

**Goroutines**

Uma *goroutine* é uma função leve que é executada de forma concorrente com outras goroutines no mesmo espaço de endereço. Elas são gerenciadas pela runtime do Go, permitindo a criação de um grande número de goroutines sem sobrecarregar o sistema.

No nosso projeto, cada "caixa" do banco é representado por uma goroutine, permitindo que múltiplos caixas realizem operações bancárias (como depósitos) ao mesmo tempo.

**Exemplo no código (main.go):**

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

Neste trecho, `go func(...)` inicia uma nova goroutine. O `WaitGroup` (`wg`) é usado para sincronizar a execução, garantindo que o programa principal aguarde todas as goroutines finalizarem antes de prosseguir.

**Channels**

*Channels* são um mecanismo de comunicação entre goroutines. No nosso projeto, eles são usados para controlar o acesso concorrente às contas bancárias, evitando conflitos e garantindo a consistência dos dados.

**Exemplo no código (Conta.go):**

```go
func (c *Conta) RealizarDeposito(valor Dinheiro.Dinheiro, acessoConta chan bool) error {
    acessoConta <- true                     // Solicita acesso à conta
    defer func() { acessoConta <- false }() // Libera o acesso ao final da função

    // ... lógica do depósito
}
```

Aqui, o channel `acessoConta` atua como um "semáforo". A goroutine envia `true` para o channel para solicitar acesso à conta. Se outra goroutine já estiver acessando a conta, a goroutine atual ficará bloqueada até que o acesso seja liberado (quando outra goroutine enviar `false` para o channel). O `defer` garante que o acesso seja liberado mesmo se ocorrer um erro durante a operação.

**Controle de Concorrência com `GerenciadorConcorrencia`**

Para gerenciar o acesso às contas de forma centralizada, utilizamos a struct `GerenciadorConcorrencia`. Ela mantém um mapa de channels, onde cada chave é o ID da conta e o valor é o channel associado a ela.

**Exemplo no código (Conta.go):**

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
    g.acessoContas[contaID] = make(chan bool, 1) // Canal bufferizado
    return g.acessoContas[contaID]
}
```

O método `ObterAcessoConta` cria um canal *bufferizado* (com capacidade para armazenar um valor) para cada conta, permitindo que uma goroutine acesse a conta sem bloquear imediatamente.

**Benefícios da Concorrência**

* **Eficiência:** Permite que múltiplas tarefas sejam executadas simultaneamente, melhorando o desempenho em sistemas com múltiplos núcleos de processamento.
* **Escalabilidade:** Facilita o desenvolvimento de sistemas que podem lidar com um grande número de requisições concorrentes.
* **Aproveitamento de Recursos:** Permite que o programa utilize os recursos de hardware de forma mais eficiente, evitando ociosidade.

**Testes e Garantia de Qualidade**

Em projetos concorrentes, os testes são ainda mais importantes para garantir o funcionamento correto do sistema em diferentes cenários de execução. É fundamental testar o comportamento do código em situações onde múltiplas goroutines estão acessando os mesmos recursos compartilhados.

**Conclusão**

Este projeto demonstra como utilizar goroutines e channels para implementar operações concorrentes de forma segura e eficiente em Go. A combinação dessas funcionalidades permite que múltiplas operações bancárias ocorram simultaneamente, sem risco de inconsistência de dados, proporcionando um sistema mais escalável e responsivo.

**Próximos Passos**

* **Implementar testes unitários** para garantir o funcionamento correto das operações concorrentes.
* **Explorar outros padrões de concorrência em Go**, como o uso de `sync.WaitGroup` e `sync.Mutex`.
* **Aplicar esses conceitos em projetos mais complexos**, como sistemas distribuídos ou aplicações web com alta demanda.

**Referências**

* [Goroutines](https://go.dev/tour/concurrency/1)
* [Channels](https://go.dev/tour/concurrency/2)
* [sync Package](https://pkg.go.dev/sync) 

