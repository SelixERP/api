# Guia de Integração via API Key

Guia passo a passo para cadastrar **clientes** (com endereços e contatos) e **produtos** via API utilizando autenticação por **API Key**.

## Autenticação

A API suporta autenticação via header `X-API-Key`. A chave é criada por um Admin no painel e possui uma role associada (User, Manager ou Admin) que define as permissões.

Para utilizar os endpoints de criação de clientes e produtos, a API Key deve ter **role Manager ou Admin**.

### Header de Autenticação

Todas as requisições devem incluir o header:

```text
X-API-Key: sk_sua_chave_aqui
```

> **Nota:** O prefixo `sk_` é obrigatório. A chave completa é exibida apenas no momento da criação.

### Base URL

```text
https://app.selix.com
```

---

## Documentação de Clientes

A documentação detalhada de clientes foi movida para [`customers.md`](customers.md).

- Criação de clientes PF e PJ
- Cadastro de endereços e contatos
- Consulta do cliente completo

---

## Documentação de Produtos

A documentação detalhada de produtos foi movida para [`products.md`](products.md).

- Criação de produtos simples
- Produtos com marca, categorias e variações
- Exemplos completos de payloads

> Para a importação unificada de produtos de sistemas externos, consulte [`product-imports.md`](product-imports.md).

---

## Erros Comuns

### Autenticação

| HTTP | Descrição | Solução |
| ---- | --------- | ------- |
| `401` | API Key ausente ou inválida | Verifique o header `X-API-Key` |
| `403` | Permissão insuficiente | A API Key precisa de role `Manager` ou `Admin` |

### Clientes

| HTTP | Código | Descrição |
| ---- | ------ | --------- |
| `400` | `INVALID_DOCUMENT` | CPF/CNPJ inválido |
| `422` | `DUPLICATE_DOCUMENT` | Documento já cadastrado no tenant |
| `422` | `CUSTOMER_ALREADY_EXISTS` | Já existe um cliente para esta pessoa |
| `422` | `CUSTOMER_CODE_ALREADY_EXISTS` | Código do cliente já em uso |

### Endereços e Contatos

| HTTP | Código | Descrição |
| ---- | ------ | --------- |
| `404` | `PERSON_NOT_FOUND` | `personId` não encontrado |
| `404` | `ADDRESS_NOT_FOUND` | Endereço não encontrado |
| `404` | `CONTACT_NOT_FOUND` | Contato não encontrado |

### Produtos

| HTTP | Código | Descrição |
| ---- | ------ | --------- |
| `422` | `PRODUCT_SKU_EXISTS` | SKU já existe para outro produto |
| `422` | `BARCODE_CODE_EXISTS` | Código de barras já existe no tenant |
| `422` | `PRODUCT_VARIANT_SKU_EXISTS` | SKU da variação já existe |
| `422` | `PRODUCT_VARIANT_COMBINATION_EXISTS` | Combinação de variação já existe |

### Formato de Erro (ProblemDetails — RFC 7807)

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Validation Error",
  "status": 422,
  "detail": "CUSTOMER_ALREADY_EXISTS",
  "errors": {}
}
```
