# Product Import API

API para importação de produtos de sistemas externos (formato Mestre/Plug4Market).

## Overview

A API de importação permite:

- Importar um único produto ou um lote de produtos
- Criar automaticamente marcas, tipos de variação e valores quando não existirem
- Atualizar produtos já importados (idempotência via mapeamento externo)
- Upload de imagens em base64
- Modo dry-run para validação sem persistência
- Preços por canal de venda e preços promocionais

**Autorização:** Requer role `Manager` e access token válido.

---

## Endpoints

### Importar Produto Único

```text
POST https://app.selix.com/api/v1/product-imports?dryRun=false&skipImages=false
Header: X-API-Key: sk_sua_chave_aqui
```

| Parâmetro | Tipo | Default | Descrição |
| --------- | ---- | ------- | --------- |
| `dryRun` | `bool` | `false` | Valida sem persistir dados |
| `skipImages` | `bool` | `false` | Ignora o upload de imagens |

**Request Body:** `MestreProductImportDto` (JSON)

**Response:** `ProductImportResultDto`

### Importar Lote

```text
POST https://app.selix.com/api/v1/product-imports/batch?dryRun=false&skipImages=false
Header: X-API-Key: sk_sua_chave_aqui
```

**Request Body:** Array de `MestreProductImportDto`

**Response:** `ProductImportBatchResultDto`

---

## Request Body

```json
{
  "productId": "43236",
  "name": "Roçadeira Lateral Elétrica Gre-2000w Garthen Carretel",
  "origin": 1,
  "brand": "GARTHEN",
  "description": "<p>Descrição em HTML do produto...</p>",
  "width": 16.0,
  "height": 23.0,
  "length": 94.0,
  "weight": 6000.0,
  "model": "GRE-2000",
  "ncm": "8467.29.99",
  "unitOfMeasure": "un",
  "sku": "43236",
  "categories": [
    "ed1cd86f-67fa-409a-af29-8c4c04722029"
  ],
  "salesChannels": [
    "Shopee",
    "MercadoLivre"
  ],
  "images": [
    {
      "sku": "",
      "order": 1,
      "base64": "UklGRoh..."
    },
    {
      "sku": "Variacao-01",
      "order": 2,
      "base64": "UklGRs6..."
    }
  ],
  "variations": [
    {
      "sku": "Variacao-01",
      "barcode": "7898040488581",
      "active": true,
      "price": 697.44,
      "forSale": {
        "price": 500.0,
        "startDate": "2026-01-01T00:00:00.000Z",
        "endDate": "2027-01-01T00:00:00.000Z"
      },
      "salesChannelPrices": [
        {
          "id": "Shopee",
          "price": 635.0,
          "forSale": {
            "price": 450.0,
            "startDate": null,
            "endDate": null
          }
        },
        {
          "id": "MercadoLivre",
          "price": 633.99
        }
      ],
      "stock": 2.0,
      "values": [
        {
          "id": "5bd20d6018158a00017de585",
          "name": "voltage",
          "value": "127V"
        },
        {
          "id": "5bb920563495e6000158761f",
          "name": "color",
          "value": "Laranja"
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
| `productId` | `string` | Sim | ID externo do produto no sistema de origem |
| `name` | `string` | Sim | Nome do produto (max 255 chars) |
| `origin` | `int` | Sim | Código SEFAZ de origem (0-8) |
| `brand` | `string?` | Não | Nome da marca — criada automaticamente se não existir |
| `description` | `string?` | Não | Descrição do produto, aceita HTML (max 10000 chars). O texto puro é extraído automaticamente |
| `width` | `decimal?` | Não | Largura em cm (≥ 0) |
| `height` | `decimal?` | Não | Altura em cm (≥ 0) |
| `length` | `decimal?` | Não | Comprimento em cm (≥ 0) |
| `weight` | `decimal?` | Não | Peso em gramas (≥ 0) |
| `model` | `string?` | Não | Modelo (max 100 chars) |
| `ncm` | `string?` | Não | Código NCM (max 20 chars) |
| `unitOfMeasure` | `string?` | Sim | Abreviação da unidade de medida (ex: `un`, `kg`) |
| `sku` | `string?` | Não | SKU do produto (max 100 chars) |
| `categories` | `Guid[]?` | Não | IDs das categorias do produto (não pode ser vazio quando informado) |
| `salesChannels` | `string[]?` | Não | Nomes dos canais de venda. Valores possíveis: `Shopee`, `MercadoLivre`, `MagazineLuiza`, `LojaIntegrada` |
| `images` | `Image[]?` | Não | Lista de imagens do produto |
| `variations` | `Variation[]?` | Não | Lista de variações do produto |

### Códigos de Origem (SEFAZ)

| Código | Descrição |
| ------ | --------- |
| `0` | Nacional |
| `1` | Estrangeira — importação direta |
| `2` | Estrangeira — adquirida no mercado interno |
| `3` | Nacional — conteúdo importado > 40% |
| `4` | Nacional — processos básicos |
| `5` | Nacional — conteúdo importado ≤ 40% |
| `6` | Estrangeira — importação direta, sem similar nacional |
| `7` | Estrangeira — mercado interno, sem similar nacional |
| `8` | Nacional — conteúdo importado > 70% |

---

## Campos da Variação

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `sku` | `string` | Sim | SKU da variação (1-100 chars) |
| `barcode` | `string?` | Não | Código de barras |
| `active` | `bool` | Sim | Status ativo |
| `price` | `decimal` | Sim | Preço base (≥ 0) — usado na tabela de preço padrão |
| `forSale` | `ForSale?` | Não | Preço promocional na tabela padrão |
| `salesChannelPrices` | `SalesChannelPrice[]?` | Não | Preços por canal de venda |
| `stock` | `decimal?` | Não | Quantidade em estoque |
| `values` | `VariationValue[]` | Sim | Atributos da variação (não pode ser vazio) |

### Campos do ForSale (Preço Promocional)

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `price` | `decimal` | Sim | Preço promocional |
| `startDate` | `DateTime?` | Não | Data de início da promoção |
| `endDate` | `DateTime?` | Não | Data de fim da promoção |

### Campos do SalesChannelPrice

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `id` | `string` | Sim | Nome do canal de venda (deve existir em `salesChannels`) |
| `price` | `decimal` | Sim | Preço no canal |
| `forSale` | `ForSale?` | Não | Preço promocional no canal |

### Campos do VariationValue

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `id` | `string?` | Não | ID externo (Plug4Market) — mantido para rastreabilidade |
| `name` | `string` | Sim | Nome do tipo de variação (ex: `color`, `voltage`, `size`) |
| `value` | `string` | Sim | Valor da variação (ex: `Laranja`, `127V`, `2.29L`) |

---

## Campos da Imagem

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `sku` | `string?` | Não | SKU da variação associada. Quando vazio/null, a imagem pertence ao produto |
| `order` | `int` | Sim | Ordem de exibição (≥ 0). A primeira imagem (menor order) é definida como primária |
| `base64` | `string` | Sim | Conteúdo da imagem codificado em base64 |

---

## Responses

### Importação Única — `ProductImportResultDto`

```json
{
  "externalProductId": "43236",
  "sku": "43236",
  "productId": "a1b2c3d4-...",
  "status": "Created",
  "errors": []
}
```

| Campo | Tipo | Descrição |
| ----- | ---- | --------- |
| `externalProductId` | `string` | ID externo enviado no request |
| `sku` | `string?` | SKU do produto |
| `productId` | `Guid?` | ID interno do produto criado/atualizado |
| `status` | `string` | `Created`, `Updated`, `Skipped` ou `Failed` |
| `errors` | `string[]` | Lista de erros (quando `status = Failed`) |

### Importação em Lote — `ProductImportBatchResultDto`

```json
{
  "total": 10,
  "created": 7,
  "updated": 2,
  "skipped": 0,
  "failed": 1,
  "items": [
    {
      "externalProductId": "43236",
      "sku": "43236",
      "productId": "a1b2c3d4-...",
      "status": "Created",
      "errors": []
    }
  ]
}
```

---

## Comportamento

### Idempotência

A API utiliza um mapeamento (`ProductImportMapping`) para rastrear produtos já importados via `sourceSystem = "Mestre"` e `externalProductId`. Se o produto já foi importado, ele é **atualizado** ao invés de duplicado.

### Criação Automática

- **Marca (Brand):** Criada automaticamente caso o nome informado não exista no tenant.
- **Tipos de Variação:** Criados automaticamente a partir dos `values.name` das variações (ex: `color`, `voltage`).
- **Valores de Variação:** Criados automaticamente a partir dos `values.value` (ex: `Laranja`, `127V`).

### Descrição HTML

Quando a descrição contém HTML, o sistema extrai automaticamente o texto puro e salva em `descriptionPlainText` para buscas.

### Preços por Canal de Venda

Os preços seguem a hierarquia de tabelas de preço:

1. **Tabela padrão:** Usa o `price` da variação.
2. **Tabela por canal:** Usa o `salesChannelPrices[].price` para cada canal.
3. **Preço promocional:** Registrado via `forSale` tanto na tabela padrão quanto por canal.

### Imagens

- O tipo da imagem é detectado automaticamente a partir do conteúdo base64.
- Máximo de 10 imagens por produto/variação.
- Use `skipImages=true` para importar sem fazer upload das imagens.

### Dry Run

Com `dryRun=true`, toda a validação é executada mas nenhum dado é persistido. Útil para verificar se o payload está correto antes de executar a importação real.

---

## HTTP Status Codes

| Status | Descrição |
| ------ | --------- |
| `200 OK` | Importação processada (verificar `status` de cada item) |
| `400 Bad Request` | Erro de validação no request |
| `401 Unauthorized` | Token inválido ou ausente |
| `403 Forbidden` | Usuário não possui role `Manager` |
