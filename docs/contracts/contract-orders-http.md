---
type: contract
contract: orders-http
status: production
domains: ["[[domain-ordenes]]"]
---

# Contrato: HTTP de órdenes

Productor y consumidor: entrada `contracts.orders-http` de
[`manifest.yaml`](../../manifest.yaml). En producción: lo produce
`renovarte-ordenes` (spec 0017).

**Schema (única fuente):** `specs/0017-carrito-orden-compra/rfc-servicio-ordenes.md`
§3.

## Qué hay que saber antes de tocarlo

- Tiene dos endpoints: `GET /v1/estado` (disponibilidad y token de
  formulario) y `POST /v1/ordenes` (crear la orden).
- El servidor recalcula todo contra el catálogo publicado. El cliente no
  manda precios que se usen.
- Los reintentos del cliente son idempotentes: la misma orden nunca se
  entrega dos veces.
