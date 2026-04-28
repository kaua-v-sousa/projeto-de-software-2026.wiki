# Diagrama de Classes de Projeto

## 📌 Descrição
Este diagrama foi derivado diretamente dos Diagramas de Sequência dos casos de uso UC1, UC2 e UC3. Cada mensagem recebida por um objeto no diagrama de sequência resulta em um método implementado na respectiva classe.

> **Diferença em relação ao Diagrama de Classes de Domínio:** o diagrama de domínio representa a estrutura estática do negócio. O diagrama de classes de **projeto** é gerado a partir da realização dos casos de uso nos diagramas de sequência, incluindo as classes Boundary e Control do padrão MVC.

---

## Parte 1 – UC1: Realizar Assinatura

Classes geradas a partir do diagrama de sequência do UC1: viewAssinatura, ctlAssinatura, Assinante, CodigoSMS e Assinatura.

![Classes de Projeto – UC1 Realizar Assinatura]
<img width="1412" height="365" alt="Captura de Tela 2026-04-28 às 16 01 49" src="https://github.com/user-attachments/assets/74c41bdb-3c7c-4d10-bbe7-98ee7021e97d" />

---

## Parte 2 – UC2: Montar Cesta Semanal

Classes geradas a partir do diagrama de sequência do UC2: viewCesta, ctlCesta, Catalogo, Cesta e ItemCesta.

![Classes de Projeto – UC2 Montar Cesta Semanal]
<img width="1409" height="283" alt="Captura de Tela 2026-04-28 às 16 01 58" src="https://github.com/user-attachments/assets/246009ca-3aac-45e5-8716-503112ac0f1a" />

---

## Parte 3 – UC3: Processar Pagamento

Classes geradas a partir do diagrama de sequência do UC3: viewPagamento, ctlPagamento, CartaoCredito, Pagamento e Assinatura.

![Classes de Projeto – UC3 Processar Pagamento]
<img width="1417" height="311" alt="Captura de Tela 2026-04-28 às 16 02 09" src="https://github.com/user-attachments/assets/bcf50e96-b23a-4117-a362-6079a5f44cb0" />

---

## Parte 4 – Hierarquia de Produto e Classes de Suporte

Hierarquia de generalização/especialização da superclasse Produto (Fruta, Legume, Verdura) e classes de suporte: PlanoAssinatura, EnderecoEntrega e PreferenciaEntrega.

![Classes de Projeto – Hierarquia Produto e Classes de Suporte]
<img width="1434" height="807" alt="Captura de Tela 2026-04-28 às 16 14 36" src="https://github.com/user-attachments/assets/647bedfa-5531-4a3a-9806-4a2a1ad32986" />


---

## 🗂️ Classes por categoria

### «boundary» – Interfaces
| Classe | Métodos |
|---|---|
| viewAssinatura | iniciar(), inserirDados(celular), exibirConfirmacao() |
| viewCesta | abrirCesta(), adicionarItem(prod, qtde), confirmarCesta() |
| viewPagamento | abrirFormPagamento(), confirmarPagamento(), exibirComprovante() |

### «control» – Controladores
| Classe | Métodos |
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

## 🔗 Relacionamentos principais
- `viewAssinatura` → usa → `ctlAssinatura`
- `viewCesta` → usa → `ctlCesta`
- `viewPagamento` → usa → `ctlPagamento`
- `ctlAssinatura` → «create» → `CodigoSMS`, `Assinatura`
- `ctlCesta` → «create» → `Cesta`, `ItemCesta`
- `ctlPagamento` → «create» → `Pagamento`
- `Cesta` ◆→ `ItemCesta` (composição 1..*)
- `Fruta`, `Legume`, `Verdura` △→ `Produto` (herança)

## 📎 Correspondência com Diagramas de Sequência
Todos os métodos foram identificados a partir das mensagens trocadas nos diagramas de sequência UC1, UC2 e UC3.

---
*FeiraNaBox · Projeto de Software · Mackenzie 2026 · Kauã Sousa – RA: 10444362*