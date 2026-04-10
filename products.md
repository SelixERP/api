# Cadastro de Produtos

Guia para cadastrar **produtos** via API com autenticação por **API Key**.

> Para a importação unificada de produtos de sistemas externos, consulte [`product-imports.md`](product-imports.md).

## Autenticação

Todas as requisições devem incluir o header:

```http
X-API-Key: sk_sua_chave_aqui
```

> Para criar produtos, a API Key deve ter role **Manager** ou **Admin**.
>
> Se precisar da visão geral de autenticação, consulte o [`README.md`](README.md).

### Base URL

```text
https://app.selix.com
```

---

## 1. Criar Produto Simples

```http
POST /api/v1/products
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "name": "Camiseta Básica Branca",
  "description": "Camiseta 100% algodão, cor branca",
  "sku": "CAM-BAS-BRA",
  "price": 49.90,
  "costPrice": 22.50,
  "stockQuantity": 100,
  "minStockQuantity": 10,
  "isActive": true,
  "hasVariations": false,
  "barcodes": [
    {
      "code": "7891234567890",
      "description": "EAN-13 principal",
      "isActive": true,
      "sortOrder": 0
    }
  ]
}
```

**Resposta (201 Created):**

```json
{
  "id": "p1p2p3p4-e5f6-7890-abcd-ef1234567890",
  "name": "Camiseta Básica Branca",
  "description": "Camiseta 100% algodão, cor branca",
  "sku": "CAM-BAS-BRA",
  "price": 49.90,
  "costPrice": 22.50,
  "stockQuantity": 100,
  "minStockQuantity": 10,
  "isActive": true,
  "hasVariations": false,
  "barcodes": [
    {
      "id": "b1b2b3b4-0000-0000-0000-000000000000",
      "code": "7891234567890",
      "description": "EAN-13 principal",
      "isPrimary": true,
      "isActive": true
    }
  ],
  "createdAt": "2026-03-31T10:05:00Z"
}
```

---

## 2. Criar Produto com Categorias e Marca

Para associar categorias e marca, é necessário obter os IDs previamente:

```http
GET /api/v1/product-categories/tree
X-API-Key: sk_sua_chave_aqui
```

```http
GET /api/v1/product-brands/active
X-API-Key: sk_sua_chave_aqui
```

Em seguida, crie o produto com as associações:

```http
POST /api/v1/products
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "name": "Notebook Dell Inspiron 15",
  "description": "Notebook Dell Inspiron 15, Intel i7, 16GB RAM, 512GB SSD",
  "sku": "NOTE-DELL-I15",
  "price": 4299.00,
  "costPrice": 3200.00,
  "stockQuantity": 25,
  "minStockQuantity": 5,
  "isActive": true,
  "hasVariations": false,
  "brandId": "brand-uuid-aqui",
  "categoryIds": [
    "categoria-uuid-1",
    "categoria-uuid-2"
  ],
  "barcodes": [
    {
      "code": "7891234567891",
      "description": "EAN-13",
      "isActive": true,
      "sortOrder": 0
    }
  ]
}
```

---

## 3. Criar Produto com Variações

Produtos com variações requerem que os **tipos de variação** já existam. Consulte ou crie-os primeiro:

### Passo 1: Consultar tipos de variação existentes

```http
GET /api/v1/variation-types/all
X-API-Key: sk_sua_chave_aqui
```

**Resposta:**

```json
[
  {
    "id": "vt-cor-uuid",
    "name": "Cor",
    "values": [
      { "id": "val-azul-uuid", "value": "Azul" },
      { "id": "val-vermelho-uuid", "value": "Vermelho" },
      { "id": "val-preto-uuid", "value": "Preto" }
    ]
  },
  {
    "id": "vt-tamanho-uuid",
    "name": "Tamanho",
    "values": [
      { "id": "val-p-uuid", "value": "P" },
      { "id": "val-m-uuid", "value": "M" },
      { "id": "val-g-uuid", "value": "G" }
    ]
  }
]
```

### Passo 2: Criar o produto com variações

```http
POST /api/v1/products
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "name": "Camiseta Premium",
  "description": "Camiseta premium com diversas cores e tamanhos",
  "sku": "CAM-PREM",
  "price": 89.90,
  "costPrice": 40.00,
  "stockQuantity": 0,
  "isActive": true,
  "hasVariations": true,
  "brandId": "brand-uuid-aqui",
  "categoryIds": ["categoria-uuid"],
  "variationTypeIds": ["vt-cor-uuid", "vt-tamanho-uuid"],
  "variants": [
    {
      "sku": "CAM-PREM-AZU-P",
      "price": 89.90,
      "costPrice": 40.00,
      "stockQuantity": 20,
      "isActive": true,
      "variationTypeValueIds": ["val-azul-uuid", "val-p-uuid"],
      "barcodes": [
        {
          "code": "7891234500001",
          "description": "Azul P",
          "isActive": true,
          "sortOrder": 0
        }
      ]
    },
    {
      "sku": "CAM-PREM-AZU-M",
      "price": 89.90,
      "costPrice": 40.00,
      "stockQuantity": 30,
      "isActive": true,
      "variationTypeValueIds": ["val-azul-uuid", "val-m-uuid"],
      "barcodes": [
        {
          "code": "7891234500002",
          "description": "Azul M",
          "isActive": true,
          "sortOrder": 0
        }
      ]
    },
    {
      "sku": "CAM-PREM-VER-P",
      "price": 89.90,
      "costPrice": 40.00,
      "stockQuantity": 15,
      "isActive": true,
      "variationTypeValueIds": ["val-vermelho-uuid", "val-p-uuid"],
      "barcodes": [
        {
          "code": "7891234500003",
          "description": "Vermelho P",
          "isActive": true,
          "sortOrder": 0
        }
      ]
    }
  ]
}
```

---

## Campos do Produto

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `name` | `string` | Sim | Nome do produto — max 255 |
| `unitOfMeasureId` | `uuid` | Não | Unidade de medida |
| `description` | `string` | Não | Descrição — max 2000 |
| `sku` | `string` | Não | Código interno (único por tenant) — max 100 |
| `price` | `number` | Sim | Preço de venda (≥ 0) |
| `costPrice` | `number` | Não | Preço de custo (≥ 0) |
| `stockQuantity` | `integer` | Sim | Quantidade em estoque (≥ 0) |
| `minStockQuantity` | `integer` | Não | Quantidade mínima para alerta |
| `isActive` | `boolean` | Sim | Status ativo |
| `hasVariations` | `boolean` | Sim | Se o produto tem variações |
| `brandId` | `uuid` | Não | ID da marca |
| `categoryIds` | `uuid[]` | Não | IDs das categorias |
| `variationTypeIds` | `uuid[]` | Não | IDs dos tipos de variação (quando `hasVariations = true`) |
| `barcodes` | `array` | Não | Códigos de barras do produto |
| `variants` | `array` | Não | Variações do produto |

## Campos da Variação

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `sku` | `string` | Não | SKU da variação (único por tenant) |
| `price` | `number` | Sim | Preço da variação (≥ 0) |
| `costPrice` | `number` | Não | Custo da variação (≥ 0) |
| `stockQuantity` | `integer` | Sim | Estoque da variação (≥ 0) |
| `isActive` | `boolean` | Sim | Status ativo |
| `variationTypeValueIds` | `uuid[]` | Sim | IDs dos valores de variação (ex: Azul + P) |
| `barcodes` | `array` | Não | Códigos de barras da variação |

## Campos do Código de Barras

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `code` | `string` | Sim | EAN/GTIN/UPC (único por tenant) — max 50 |
| `description` | `string` | Não | Descrição — max 100 |
| `isActive` | `boolean` | Sim | Status ativo |
| `sortOrder` | `integer` | Sim | Ordem de exibição |

---

## Exemplo Passo a Passo

### Passo 4: Criar produto

```bash
curl -X POST https://app.selix.com/api/v1/products \
  -H "X-API-Key: sk_sua_chave_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mouse Gamer RGB",
    "description": "Mouse gamer com iluminação RGB e 6 botões programáveis",
    "sku": "MOUSE-GAMER-001",
    "price": 149.90,
    "costPrice": 75.00,
    "stockQuantity": 50,
    "minStockQuantity": 10,
    "isActive": true,
    "hasVariations": false,
    "barcodes": [
      {
        "code": "7891234599999",
        "description": "EAN-13",
        "isActive": true,
        "sortOrder": 0
      }
    ]
  }'
```

---

## Erros Comuns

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
  "detail": "PRODUCT_SKU_EXISTS",
  "errors": {}
}
```
