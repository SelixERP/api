# Importação de Clientes

Guia passo a passo para cadastrar **clientes** (com endereços e contatos) via API utilizando autenticação por **API Key**.

## Autenticação

Todas as requisições devem incluir o header:

```http
X-API-Key: sk_sua_chave_aqui
```

> Para criar clientes, a API Key deve ter role **Manager** ou **Admin**.
>
> Se precisar da visão geral de autenticação, consulte o [`README.md`](README.md).

### Base URL

```text
https://app.selix.com
```

---

## Fluxo Completo

O sistema utiliza o **Party Pattern**: um `Customer` é um papel contextual associado a uma `Person`. Endereços e contatos pertencem à `Person`.

1. **Criar o Cliente** (cria a `Person` automaticamente)
2. **Adicionar Endereços** à `Person`
3. **Adicionar Contatos** à `Person`
4. **Consultar o Cliente Completo**

---

## 1. Criar Cliente

### 1.1 Criar Cliente (Pessoa Física)

```http
POST /api/v1/customers
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "personType": "Individual",
  "name": "João da Silva",
  "document": "12345678909",
  "birthDate": "1990-05-15",
  "gender": "Male",
  "customerCode": "CLI-001",
  "creditLimit": 5000.00,
  "isExemptFromTax": false
}
```

**Resposta (201 Created):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "personId": "f0e1d2c3-b4a5-6789-0abc-def123456789",
  "name": "João da Silva",
  "personType": "Individual",
  "document": "12345678909",
  "formattedDocument": "123.456.789-09",
  "customerCode": "CLI-001",
  "status": "Active",
  "creditLimit": 5000.00,
  "isExemptFromTax": false,
  "totalPurchases": 0,
  "createdAt": "2026-03-31T10:00:00Z"
}
```

> **Importante:** Guarde o `personId` da resposta — ele será usado para adicionar endereços e contatos.

### 1.2 Criar Cliente (Pessoa Jurídica)

```http
POST /api/v1/customers
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "personType": "LegalEntity",
  "name": "Empresa XYZ Ltda",
  "tradeName": "XYZ Comércio",
  "document": "12345678000195",
  "customerCode": "CLI-002",
  "creditLimit": 50000.00,
  "stateRegistration": "123456789",
  "isExemptFromTax": false
}
```

### Campos do Customer

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `personType` | `string` | Sim | `"Individual"` (PF) ou `"LegalEntity"` (PJ) |
| `name` | `string` | Sim | Nome completo ou razão social (max 200) |
| `tradeName` | `string` | Não | Nome fantasia (max 200) |
| `document` | `string` | Não | CPF (11 dígitos) ou CNPJ (14 dígitos) — apenas dígitos |
| `birthDate` | `string` | Não | Data de nascimento (ISO 8601: `YYYY-MM-DD`) |
| `gender` | `string` | Não | `"Male"`, `"Female"`, `"Other"`, `"PreferNotToSay"` |
| `customerCode` | `string` | Não | Código do cliente (único por tenant) |
| `creditLimit` | `number` | Não | Limite de crédito (≥ 0) |
| `isExemptFromTax` | `boolean` | Não | Isento de impostos (padrão: `false`) |
| `taxExemptionReason` | `string` | Condicional | Obrigatório se `isExemptFromTax = true` |
| `stateRegistration` | `string` | Não | Inscrição estadual |
| `municipalRegistration` | `string` | Não | Inscrição municipal |
| `defaultPriceTableId` | `uuid` | Não | Tabela de preços padrão do cliente |

### Regras de Negócio

- Se já existe uma `Person` com o mesmo documento no tenant, ela é **reutilizada**.
- Não é permitido criar dois `Customer` para a mesma `Person`.
- CPF/CNPJ são validados para documentos brasileiros (sem formatação).
- O `customerCode` deve ser único dentro do tenant.

---

## 2. Adicionar Endereço

Use o `personId` retornado na criação do cliente:

```http
POST /api/v1/persons/{personId}/addresses
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "label": "Casa",
  "type": "Home",
  "street": "Rua das Flores",
  "number": "123",
  "complement": "Apto 45",
  "neighborhood": "Centro",
  "cityName": "São Paulo",
  "cityCode": "3550308",
  "cityCodeSystem": "IBGE",
  "stateCode": "SP",
  "countryId": "BR",
  "postalCode": "01234-567",
  "isPrimary": true
}
```

**Resposta (201 Created):**

```json
{
  "id": "11111111-2222-3333-4444-555555555555",
  "personId": "f0e1d2c3-b4a5-6789-0abc-def123456789",
  "label": "Casa",
  "type": "Home",
  "street": "Rua das Flores",
  "number": "123",
  "complement": "Apto 45",
  "neighborhood": "Centro",
  "cityName": "São Paulo",
  "cityCode": "3550308",
  "cityCodeSystem": "IBGE",
  "stateCode": "SP",
  "countryId": "BR",
  "postalCode": "01234-567",
  "isPrimary": true,
  "createdAt": "2026-03-31T10:01:00Z"
}
```

#### Exemplo: Endereço Comercial

```http
POST /api/v1/persons/{personId}/addresses
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "label": "Escritório",
  "type": "Work",
  "street": "Av. Paulista",
  "number": "1000",
  "complement": "Sala 501",
  "neighborhood": "Bela Vista",
  "cityName": "São Paulo",
  "stateCode": "SP",
  "countryId": "BR",
  "postalCode": "01310-100",
  "isPrimary": false
}
```

### Campos do Endereço

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `label` | `string` | Sim | Rótulo (ex: `"Casa"`, `"Trabalho"`) — max 100 |
| `type` | `string` | Sim | `"Home"`, `"Work"`, `"Billing"`, `"Shipping"`, `"Other"` |
| `street` | `string` | Sim | Logradouro — max 200 |
| `number` | `string` | Não | Número — max 20 |
| `complement` | `string` | Não | Complemento — max 100 |
| `neighborhood` | `string` | Não | Bairro — max 100 |
| `cityName` | `string` | Sim | Nome da cidade — max 100 |
| `cityCode` | `string` | Não | Código da cidade (ex: IBGE) |
| `cityCodeSystem` | `string` | Não | `"IBGE"`, `"ISO"`, `"PostalCode"` |
| `stateCode` | `string` | Não | Código do estado — max 10 |
| `countryId` | `string` | Sim | Código do país (ex: `"BR"`) — max 2 |
| `postalCode` | `string` | Não | CEP/Código postal — max 20 |
| `isPrimary` | `boolean` | Não | Endereço principal (padrão: `false`) |

### Regras de Endereço

- Apenas **um endereço pode ser principal** por pessoa.
- O **primeiro endereço** criado é automaticamente definido como principal.
- Ao definir um novo principal, o anterior perde o status.

---

## 3. Adicionar Contatos

```http
POST /api/v1/persons/{personId}/contacts
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "type": "Mobile",
  "value": "+55 11 99999-8888",
  "label": "Celular pessoal",
  "isPrimary": true
}
```

**Resposta (201 Created):**

```json
{
  "id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "personId": "f0e1d2c3-b4a5-6789-0abc-def123456789",
  "type": "Mobile",
  "value": "+55 11 99999-8888",
  "label": "Celular pessoal",
  "isPrimary": true,
  "isVerified": false,
  "createdAt": "2026-03-31T10:02:00Z"
}
```

#### Exemplo: Adicionar Email

```http
POST /api/v1/persons/{personId}/contacts
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "type": "Email",
  "value": "joao@email.com",
  "label": "Email principal",
  "isPrimary": true
}
```

#### Exemplo: Adicionar WhatsApp

```http
POST /api/v1/persons/{personId}/contacts
X-API-Key: sk_sua_chave_aqui
Content-Type: application/json

{
  "type": "WhatsApp",
  "value": "+55 11 99999-8888",
  "label": "WhatsApp comercial",
  "isPrimary": true
}
```

### Campos do Contato

| Campo | Tipo | Obrigatório | Descrição |
| ----- | ---- | ----------- | --------- |
| `type` | `string` | Sim | `"Phone"`, `"Mobile"`, `"Email"`, `"WhatsApp"`, `"Website"`, `"Instagram"`, `"LinkedIn"`, `"Other"` |
| `value` | `string` | Sim | Valor do contato — max 200 |
| `label` | `string` | Não | Rótulo descritivo — max 100 |
| `isPrimary` | `boolean` | Não | Contato principal do tipo (padrão: `false`) |

### Regras de Contato

- Apenas **um contato principal por tipo** (ex: um email principal, um celular principal).
- O **primeiro contato de cada tipo** é automaticamente definido como principal.
- Ao definir um novo principal, o anterior do mesmo tipo perde o status.

---

## 4. Consultar Cliente Completo

Para verificar o cliente com todos os endereços e contatos:

```http
GET /api/v1/customers/{customerId}
X-API-Key: sk_sua_chave_aqui
```

**Resposta (200 OK):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "personId": "f0e1d2c3-b4a5-6789-0abc-def123456789",
  "name": "João da Silva",
  "personType": "Individual",
  "document": "12345678909",
  "formattedDocument": "123.456.789-09",
  "customerCode": "CLI-001",
  "status": "Active",
  "creditLimit": 5000.00,
  "addresses": [
    {
      "id": "11111111-2222-3333-4444-555555555555",
      "label": "Casa",
      "type": "Home",
      "street": "Rua das Flores",
      "number": "123",
      "complement": "Apto 45",
      "neighborhood": "Centro",
      "cityName": "São Paulo",
      "stateCode": "SP",
      "countryId": "BR",
      "postalCode": "01234-567",
      "isPrimary": true
    }
  ],
  "contacts": [
    {
      "id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
      "type": "Mobile",
      "value": "+55 11 99999-8888",
      "label": "Celular pessoal",
      "isPrimary": true
    },
    {
      "id": "bbbbbbbb-cccc-dddd-eeee-ffffffffffff",
      "type": "Email",
      "value": "joao@email.com",
      "label": "Email principal",
      "isPrimary": true
    }
  ],
  "createdAt": "2026-03-31T10:00:00Z"
}
```

---

## Exemplo Passo a Passo

### Passo 1: Criar o cliente

```bash
curl -X POST https://app.selix.com/api/v1/customers \
  -H "X-API-Key: sk_sua_chave_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "personType": "Individual",
    "name": "Maria Oliveira",
    "document": "98765432100",
    "customerCode": "CLI-003",
    "creditLimit": 10000.00,
    "isExemptFromTax": false
  }'
```

Guarde o `personId` da resposta (ex: `"personId": "abc123-..."`).

### Passo 2: Adicionar endereço

```bash
curl -X POST https://app.selix.com/api/v1/persons/abc123-.../addresses \
  -H "X-API-Key: sk_sua_chave_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "label": "Residência",
    "type": "Home",
    "street": "Rua Augusta",
    "number": "500",
    "neighborhood": "Consolação",
    "cityName": "São Paulo",
    "stateCode": "SP",
    "countryId": "BR",
    "postalCode": "01304-000",
    "isPrimary": true
  }'
```

### Passo 3: Adicionar contatos

```bash
curl -X POST https://app.selix.com/api/v1/persons/abc123-.../contacts \
  -H "X-API-Key: sk_sua_chave_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "Email",
    "value": "maria@empresa.com",
    "label": "Email profissional",
    "isPrimary": true
  }'
```

```bash
curl -X POST https://app.selix.com/api/v1/persons/abc123-.../contacts \
  -H "X-API-Key: sk_sua_chave_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "Mobile",
    "value": "+55 11 98765-4321",
    "label": "Celular",
    "isPrimary": true
  }'
```

---

## Erros Comuns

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
