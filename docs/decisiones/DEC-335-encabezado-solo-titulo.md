# DEC-335: el encabezado del mapa muestra solo el título

```json
{
  "id": "DEC-335",
  "date": "2026-12-11",
  "status": "accepted",
  "issue": 335,
  "supersedes": [],
  "supersededBy": null
}
```

## Decisión

1. El encabezado del mapa (`.brand` en `packages/react-ui/src/map/MapView.tsx`) muestra solo el título «Antártida por descubrir».
2. Se quitan la rosa de los vientos que hacía de logo y el subtítulo «cuaderno de campo · desde Ushuaia». También se quitan sus estilos (`.brand .chart-compass` y `.brand p`).
3. La rosa de la vista de lista (`ListView.tsx`) y la de las viñetas cartográficas no cambian.
4. En celular el encabezado ya estaba oculto a la vista y solo lo leen los lectores de pantalla (#249). Ahí no cambia nada visible.

## Motivo

La rosa se leía como un logo genérico, hecho con IA, y no aportaba. El subtítulo no sumaba información. Sin los dos, el encabezado es más chico y deja más mapa a la vista.

## Referencias

- [Issue #335](https://github.com/Antartida3D/Antartida3D/issues/335).
- Pedido de la persona que lleva el trabajo, en la conversación del 11 de diciembre de 2026: «Sacame el logo ese de brújula que es super de IA y sacame lo de cuaderno de campo desde Ushuaia». Esta cita no representa una revisión posterior del resultado.
