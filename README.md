# Margen Real

**La ganancia real de cada venta: comisiones por medio de pago, cuotas, envíos y costos.
Y a cuánto vender para ganar lo que querés.**

Aplicación para [Tiendanube](https://www.tiendanube.com). Desarrollada en Argentina por
[Laital](https://github.com/Laital).

![Margen Real](docs/ficha-imagen-1.png)

## El problema

Tiendanube te muestra precio menos costo — el margen "de catálogo". Pero de una venta
también se descuentan la comisión de la pasarela con IVA, el costo de las cuotas sin
interés, el costo por transacción de Tiendanube, los cupones y el envío que pusiste vos.
El mismo precio no deja lo mismo según cómo te paguen: entre una transferencia y 6
cuotas de tarjeta hay más de 25 puntos de diferencia. Ese número nadie te lo hace.

## La solución

- **Rentabilidad del período** con la cascada completa: vendido, costos, comisiones,
  cuotas, costo por transacción, cupones y envíos bonificados. La cascada siempre cierra.
- **Cada venta con su comisión real**: la del medio con el que se cobró de verdad, según
  tu plan, tu provincia y el plazo de acreditación que elegiste. Nunca un promedio teórico.
- **"¿A cuánto lo vendo?"**: probá precio y costo sobre tu catálogo, compará en vivo
  cuánto te deja cada medio y cada plan de cuotas, y aplicá los cambios en Tiendanube
  con confirmación.
- **CMV para el contador**: costo de mercadería vendida con y sin IVA, exportable a Excel.
- **La regla de oro**: si un dato falta (un costo, una tarifa, la financiación de las
  cuotas), la app lo declara. Nunca un margen inflado.

![¿A cuánto lo vendo?](docs/ficha-imagen-2.png)

## Instalación (2 minutos)

1. Instalá la aplicación desde la Tienda de Aplicaciones de Tiendanube.
2. Abrí la pestaña **Margen Real** en tu Administrador y confirmá tu plan de Tiendanube
   (define la comisión de Pago Nube y el costo por transacción: sin ese dato no te
   mostramos números).
3. La app trae tus ventas cobradas sola. Configurá cómo cobrás (plazo y cuotas de cada
   medio) y listo.

![La cascada completa](docs/ficha-imagen-3.png)

## Preguntas frecuentes

**¿De dónde salen las comisiones que descuenta?**
De las tarifas publicadas de cada medio de pago, con IVA, según tu plan, tu provincia y
el plazo de acreditación que elegiste. ¿Negociaste una comisión distinta? La cargás y
reemplaza a la de la tabla.

**¿Qué pasa si no cargué los costos de mis productos?**
La app te muestra qué ventas quedaron sin costo y te deja completarlos desde la misma
pantalla. Mientras falten, el resultado se marca como parcial: preferimos decirte
"falta un dato" antes que mostrarte una ganancia que no es.

**¿La app puede cambiar los precios de mi tienda?**
Solo cuando vos lo confirmás. La mesa "¿A cuánto lo vendo?" edita en borrador, te
muestra la lista exacta de lo que va a cambiar y recién entonces escribe en Tiendanube.
Si un valor es inválido, no se aplica ningún cambio del lote.

**¿El costo histórico se recalcula cuando aumenta un proveedor?**
No. Cada venta guarda el costo del momento en que ocurrió: un aumento en marzo no
reescribe la ganancia de enero.

![La regla de oro](docs/ficha-imagen-4.png)

## Permisos y privacidad

- La app lee tus pedidos y tu catálogo, y solo escribe precios y costos cuando vos
  aplicás cambios desde la mesa de trabajo.
- **No almacena ningún dato de tus compradores**: ni nombres, ni emails, ni direcciones.
  Solo importes, medios de pago y productos — lo necesario para calcular tu margen.
- No inyecta scripts en tu tienda: trabaja del lado del servidor.
- Política de privacidad: [tn-margen.vercel.app/privacidad](https://tn-margen.vercel.app/privacidad)

## Precios

$14.900 por mes con 14 días de prueba gratis. Todas las funciones incluidas, sin límite
de productos ni de ventas. Se cobra junto con tu factura de Tiendanube.

## Soporte

[laital.apps@gmail.com](mailto:laital.apps@gmail.com) — de lunes a viernes de 9 a 18 h,
con respuesta dentro de las 24 horas hábiles.
