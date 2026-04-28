# Diagramas de Sequência

## 📌 Descrição

Esta página apresenta os Diagramas de Sequência do sistema FeiraNaBox para cada cenário de caso de uso, modelando a interação entre objetos e a distribuição de responsabilidades entre classes Boundary, Control e Entity.

---

## UC1 – Realizar Assinatura

### Cenário principal
O Assinante acessa o sistema, informa o celular, valida o código SMS recebido, seleciona o plano desejado e confirma a assinatura. O sistema gera um protocolo e registra a assinatura.

### Diagrama

![Diagrama de Sequência – Realizar Assinatura](COLE_AQUI_O_LINK_DA_IMAGEM_UC1)

### Objetos participantes
| Objeto | Estereótipo | Responsabilidade |
|---|---|---|
| viewAssinatura | «boundary» | Interface com o Assinante |
| ctlAssinatura | «control» | Coordena o fluxo da assinatura |
| Assinante | «entity» | Dados do cliente |
| CodigoSMS | «entity» | Validação do celular via SMS |
| Assinatura | «entity» | Registro da assinatura |

---

## UC2 – Montar Cesta Semanal

### Cenário principal
O Assinante acessa a tela de cesta, visualiza o catálogo de produtos disponíveis e adiciona itens (frutas, legumes, verduras) dentro do limite do seu plano. Ao confirmar, a cesta é salva no sistema.

### Diagrama

![Diagrama de Sequência – Montar Cesta Semanal](COLE_AQUI_O_LINK_DA_IMAGEM_UC2)

### Objetos participantes
| Objeto | Estereótipo | Responsabilidade |
|---|---|---|
| viewCesta | «boundary» | Interface de seleção de produtos |
| ctlCesta | «control» | Coordena montagem e salvamento da cesta |
| Catalogo | «entity» | Lista de produtos disponíveis |
| Cesta | «entity» | Conjunto de itens selecionados |
| ItemCesta | «entity» | Produto + quantidade dentro da cesta |

---

## UC3 – Processar Pagamento

### Cenário principal
O Assinante confirma o pagamento informando os dados do cartão. O sistema valida o cartão, processa a cobrança e, se aprovada, registra o pagamento e ativa a assinatura. Em caso de recusa, exibe mensagem de erro.

### Diagrama

![Diagrama de Sequência – Processar Pagamento](COLE_AQUI_O_LINK_DA_IMAGEM_UC3)

### Objetos participantes
| Objeto | Estereótipo | Responsabilidade |
|---|---|---|
| viewPagamento | «boundary» | Interface de pagamento |
| ctlPagamento | «control» | Coordena processamento da cobrança |
| CartaoCredito | «entity» | Dados e validação do cartão |
| Pagamento | «entity» | Registro da cobrança |
| Assinatura | «entity» | Atualização de status após pagamento |

---

## 📎 Correspondência com Protótipo

Cada diagrama de sequência corresponde a uma tela do protótipo desenvolvido na etapa anterior:

- UC1 → Tela de Cadastro / Assinatura
- UC2 → Tela de Montagem de Cesta
- UC3 → Tela de Pagamento

---

*FeiraNaBox · Projeto de Software · Mackenzie 2026 · Kauã Sousa – RA: 10444362*