# CafeteriaEdecius - API

Este README descreve as rotas disponíveis na API da aplicação CafeteriaEdecius e fornece exemplos de JSON para enviar em requisições.

**Base URL**: `http://localhost:3000`

**Como usar**: a API espera JSON no corpo das requisições (`Content-Type: application/json`).

**Rotas**

- **Clientes**:
  - **POST /clientes**: cria um cliente.
    - Exemplo de JSON:
```json
{
  "nome": "João Silva",
  "email": "joao@example.com",
  "saldo_credit": 100.5
}
```
    - Exemplo (curl):
```powershell
curl -X POST "http://localhost:3000/clientes" -H "Content-Type: application/json" -d '{"nome":"João Silva","email":"joao@example.com","saldo_credit":100.5}'
```
  - **GET /clientes**: lista todos os clientes.

- **Produtos**:
  - **POST /produtos**: cria um produto.
    - Exemplo de JSON:
```json
{
  "nome": "Café expresso",
  "quant": 50,
  "preco": 3.5
}
```
    - Exemplo (curl):
```powershell
curl -X POST "http://localhost:3000/produtos" -H "Content-Type: application/json" -d '{"nome":"Café expresso","quant":50,"preco":3.5}'
```
  - **GET /produtos**: lista todos os produtos.

- **Recargas**:
  - **POST /recargas**: registra uma recarga de crédito para um cliente.
    - Exemplo de JSON:
```json
{
  "clienteId": 1,
  "tipo": "cartao",
  "valor": 50
}
```
    - Exemplo (curl):
```powershell
curl -X POST "http://localhost:3000/recargas" -H "Content-Type: application/json" -d '{"clienteId":1,"tipo":"cartao","valor":50}'
```
  - **GET /recargas**: lista todas as recargas.

- **Vendas**:
  - **POST /vendas**: registra uma venda (cliente compra produto).
    - Exemplo de JSON:
```json
{
  "clienteId": 1,
  "produtoId": 2,
  "quant": 1
}
```
    - Exemplo (curl):
```powershell
curl -X POST "http://localhost:3000/vendas" -H "Content-Type: application/json" -d '{"clienteId":1,"produtoId":2,"quant":1}'
```
  - **GET /vendas**: lista todas as vendas.
  - **DELETE /vendas/:id**: deleta uma venda pelo `id`.
    - Exemplo (curl):
```powershell
curl -X DELETE "http://localhost:3000/vendas/3"
```

**Observações**
- Porta padrão: `3000` (ver `src/server.ts`).
- Autenticação: não implementada (ou não documentada neste README).
- Ajuste os IDs nos exemplos conforme os dados existentes no seu banco.

Se quiser, eu posso adicionar exemplos de respostas (JSON de sucesso/erro) ou instruções para rodar o projeto localmente.
