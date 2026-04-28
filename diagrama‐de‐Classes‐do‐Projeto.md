# Diagrama de Classes de Projeto

## 📌 Descrição

Esta página apresenta o Diagrama de Classes de Projeto do sistema FeiraNaBox. Este diagrama foi derivado diretamente dos Diagramas de Sequência: cada mensagem recebida por um objeto no diagrama de sequência resulta em um método implementado na respectiva classe.

> **Diferença em relação ao Diagrama de Classes de Domínio:** O diagrama de domínio representa a estrutura estática do negócio. O diagrama de classes de **projeto** é gerado a partir da realização dos casos de uso nos diagramas de sequência, incluindo as classes Boundary e Control do padrão MVC.

---

## 🧩 Diagrama

![Diagrama de Classes de Projeto – FeiraNaBox](COLE_AQUI_O_LINK_DA_IMAGEM_CLASSES)

---

## 🗂️ Classes por categoria

### «boundary» – Interfaces
| Classe | Métodos derivados do Diagrama de Sequência |
|---|---|
| viewAssinatura | iniciar(), inserirDados(celular), exibirConfirmacao() |
| viewCesta | abrirCesta(), adicionarItem(prod, qtde), confirmarCesta() |
| viewPagamento | abrirFormPagamento(), confirmarPagamento(), exibirComprovante() |

### «control» – Controladores
| Classe | Métodos derivados do Diagrama de Sequência |
|---|---|
| ctlAssinatura | solicitarValidacao(celular), buscarAssinante(celular), validarCodigo(codigo), processarPlano(tipo) |
| ctlCesta | carregarCatalogo(), addItem(produto, qtde), salvar(cesta) |
| ctlPagamento | iniciarPagamento(valor), processarCobranca(valor), exibirComprovante() |

### «entity» – Entidades
| Classe | Principais métodos |
|---|---|
| Assinante | buscarPorCelular(cel), getDados(), setStatus(s) |
| Assinatura | criar(assinante, plano), atualizarStatus(s), getProtocolo() |
| CodigoSMS | enviarSMS(celular), verificar(codigo) |
| Cesta | criar(assinatura), addItem(prod, qtde), calcularSubtotal(), salvar() |
| ItemCesta | criar(prod, qtde), calcularSubtotal() |
| Catalogo | buscarProdutos(), getProduto(id) |
| CartaoCredito | validarCartao(dados), getDados() |
| Pagamento | criar(assinatura, valor), setStatus(s) |
| Produto *(superclasse)* | getNome(), getDescricao() |
| Fruta / Legume / Verdura | getTipo(), getDisponibilidade() |

---

## 🔗 Relacionamentos principais

- `viewAssinatura` → usa → `ctlAssinatura`
- `viewCesta` → usa → `ctlCesta`
- `viewPagamento` → usa → `ctlPagamento`
- `ctlAssinatura` → «create» → `CodigoSMS`, `Assinatura`
- `ctlCesta` → «create» → `Cesta`, `ItemCesta`
- `ctlPagamento` → «create» → `Pagamento`
- `Cesta` ◆→ `ItemCesta` (composição 1..*)
- `Fruta`, `Legume`, `Verdura` △→ `Produto` (herança)

---

## 📎 Correspondência com Diagrama de Sequência

Cada método presente nas classes acima foi identificado a partir das mensagens trocadas nos Diagramas de Sequência dos casos de uso UC1, UC2 e UC3.

---

*FeiraNaBox · Projeto de Software · Mackenzie 2026 · Kauã Sousa – RA: 10444362*