# Lista de Classes Candidatas

## 📌 Descrição
Esta página apresenta as classes candidatas identificadas a partir da análise do sistema de assinatura de cestas de produtos (como frutas, legumes e verduras), incluindo entidades principais, especializações, dados auxiliares e controle do sistema.

---

## 🧩 Entidades Principais

### 👤 Assinante
Representa o cliente do sistema.
- celular
- dados pessoais
- assinatura

---

### 📄 Assinatura
Representa a adesão do cliente a um plano.
- plano
- status
- protocolo
- data

---

### 📦 PlanoAssinatura
Define os tipos de planos disponíveis.
- tipo
- valor
- limites de itens por categoria

---

### 🛒 Cesta
Conjunto de produtos selecionados pelo cliente na semana.
- lista de produtos

---

### 🧾 ItemCesta
Relaciona os produtos dentro da cesta.
- produto
- quantidade

---

### 🥦 Produto (Superclasse)
Representa os itens disponíveis no sistema.
- nome
- descrição

---

## 🌱 Tipos de Produto (Especializações)

### 🍎 Fruta
Especialização de Produto

### 🥕 Legume
Especialização de Produto

### 🥬 Verdura
Especialização de Produto

---

## 📍 Endereço e Entrega

### 📌 EnderecoEntrega
Informações de entrega do cliente.
- rua
- número
- CEP
- cidade
- estado

---

### ⏰ PreferenciaEntrega
Define como a entrega será realizada.
- dia
- turno
- observações

---

## 💳 Pagamento

### 💰 Pagamento
Representa o pagamento realizado.
- valor
- status
- dados do cartão

---

### 💳 CartaoCredito
Dados do cartão utilizado.
- número
- validade
- CVV
- nome do titular

---

## 🔐 Autenticação e Controle

### 📱 CodigoSMS
Código utilizado para validação do usuário.
- código
- status de validação

---

### 📚 Catalogo
Lista de produtos disponíveis na semana.
- lista de produtos

---

## 📎 Observações
As classes foram identificadas com base nas funcionalidades principais do sistema, incluindo assinatura, seleção de produtos, montagem da cesta, pagamento e entrega.

A classe Produto foi definida como superclasse, com especializações para melhor organização dos itens.