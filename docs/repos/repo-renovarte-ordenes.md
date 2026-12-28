---
type: repo
repo: renovarte-ordenes
status: production
domains: ["[[domain-ordenes]]"]
---

# renovarte-ordenes

Rol, stack, contratos y proveedores: entrada
`repositories.renovarte-ordenes` de [`manifest.yaml`](../../manifest.yaml).
En producción desde la spec 0017 (AWS Lambda + Terraform con estado local, deploy manual).

## Por qué existe

El carrito necesita un servidor que reciba la orden, la valide contra el
catálogo publicado y la entregue a RenovArte. Ese servidor no puede vivir
en `renovarte-catalogo`, que no tiene runtime, y tampoco encaja en el chat.
Por eso es un repo aparte. Entrega cada orden por **dos canales** (mail y
un canal privado de Discord) y la da por aceptada si **al menos uno** la
recibió.

## Qué no hace

- No cobra ni coordina el envío: eso se resuelve después, fuera del sitio.
- No acepta precios que mande el cliente. Valida cada línea contra el
  [products.json](../contracts/contract-products-json.md) publicado.

## Documentos

La spec y el diseño están en `specs/0017-carrito-orden-compra/`. El
runbook operativo está en `docs/runbook.md` del propio repo:

- `spec.md`: alcance, AC y decisiones de producto (Ley 25.326, retención).
- `rfc-servicio-ordenes.md`: contrato HTTP, validación, doble canal,
  anti-abuso, datos personales y tope de costo.
