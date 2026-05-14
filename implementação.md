# Implementação – N2 PRJ3 – FeiraNaBox

## Descrição

Implementação dos cenários de caso de uso do sistema FeiraNaBox em Java,
com correspondência direta aos Diagramas de Sequência UML desenvolvidos
na etapa anterior. A arquitetura segue o padrão Boundary-Control-Entity (BCE).

---

## Arquitetura BCE

| Estereótipo | Classes |
|-------------|---------|
| «boundary» | ViewAssinatura, ViewCesta, ViewPagamento |
| «control» | CtlAssinatura, CtlCesta, CtlPagamento |
| «entity» | Assinante, Assinatura, CodigoSMS, Catalogo, Cesta, ItemCesta, CartaoCredito, Pagamento |
| Persistência | AssinanteDAO, AssinaturaDAO, CestaDAO, PagamentoDAO |

---

## Casos de Uso Implementados

### UC1 – Realizar Assinatura
O Assinante informa o celular, valida o código SMS recebido,
seleciona o plano e confirma a assinatura.
O sistema gera um protocolo e registra os dados.

Correspondência com o diagrama:
- `solicitarValidacao(celular)` → busca assinante + cria CodigoSMS
- `validarCodigo(sms)` → CodigoSMS.verificar(codigo)
- `processarPlano(tipo)` → Assinatura.criar(assinante, plano)
- `exibirConfirmacao(protocolo)` → exibe protocolo gerado

### UC2 – Montar Cesta Semanal
O Assinante visualiza o catálogo e adiciona produtos
dentro do limite do seu plano. Ao confirmar, a cesta é salva.

Correspondência com o diagrama:
- `carregarCatalogo()` → Catalogo.buscarProdutos() + Cesta.criar(assinatura)
- `addItem(produto, qtde)` → Cesta.addItem() → ItemCesta.criar()
- `exibirSubtotal()` → retornado após cada item adicionado
- `salvar(cesta)` → Cesta.salvar() → ok

### UC3 – Processar Pagamento
O Assinante informa os dados do cartão. O sistema valida,
processa a cobrança e ativa a assinatura se aprovada.

Correspondência com o diagrama:
- `iniciarPagamento(valor)` → CartaoCredito.validarCartao(dados)
- `processarCobranca(valor)` → Pagamento.criar(assinatura, valor)
- `atualizarStatus(ativo)` → Assinatura.atualizarStatus(ATIVA)
- `exibirComprovante()` ou `exibirErro()` conforme resultado

---

## Persistência de Dados

Os dados são salvos em arquivos CSV na pasta `data/`:

| Arquivo | Conteúdo |
|---------|----------|
| assinantes.csv | Nome, celular, e-mail |
| assinaturas.csv | Plano, protocolo, status |
| cestas.csv | Itens da cesta semanal |
| pagamentos.csv | Valor, status, código de transação |

---

## Código-fonte

O código está organizado na pasta
[src/](../tree/main/src) do repositório, dividido em:

- `src/boundary/` – objetos fronteira (views)
- `src/control/` – objetos de controle
- `src/entity/` – entidades do domínio
- `src/persistence/` – acesso aos arquivos CSV

---

## Como executar



Fluxo recomendado: UC1 → UC2 → UC3

---

## Vídeo de demonstração

https://youtu.be/npM2zKJpjag

---

*FeiraNaBox · Projeto de Software · Mackenzie 2026 · Kauã Sousa – RA: 10444362*
