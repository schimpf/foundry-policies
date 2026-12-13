# Calculadora de cuotas de socios cobradas y pendientes

> Calcula cuánto has cobrado de las cuotas de socios, cuánto queda pendiente y el porcentaje cobrado, por tarifa, como hace un control de cuotas.

- Web: https://apps.schimpf.es/small-club-dues-ledger/es/dues-collection-rate-calculator/
- App: Dues Ledger: Cuotas de socios, https://apps.schimpf.es/small-club-dues-ledger/es/index.md
## Cómo se calcula el resultado

La calculadora sigue las mismas reglas que el informe anual de Dues Ledger. Cada tarifa tiene un número de socios y un importe por socio. Las cuotas previstas son socios por importe, sumadas todas las tarifas.

Un socio que ha pagado completo no debe nada. Un socio que ha pagado una parte debe el resto. La calculadora toma el importe pendiente de los socios que no han pagado completo (su cuota menos los pagos parciales introducidos) y no deja que baje de cero. Un pago de más no reduce lo que deben otros socios.

El porcentaje cobrado es lo previsto menos lo pendiente, dividido entre lo previsto, por 100, redondeado hacia abajo a un número entero. Si no se espera nada, por ejemplo cuando todos los socios son honorarios, el resultado es 100 %.

## Ejemplo con números

Un club de ajedrez tiene 12 socios familiares con 120,00 €, 8 socios estudiantes con 60,00 € y 3 socios honorarios con 0,00 €.

| Tarifa | Previsto | Pagado completo | Pagos parciales | Pendiente |
|---|---|---|---|---|
| Familiar | 1.440,00 € | 9 | 40,00 € | 320,00 € |
| Estudiante | 480,00 € | 6 | 20,00 € | 100,00 € |
| Honorario | 0,00 € | 3 | 0,00 € | 0,00 € |

Lo previsto es 1.920,00 € y lo pendiente 420,00 €, así que se han cobrado 1.500,00 €. (1.920 menos 420) por 100 entre 1.920 da 78,125, que la app muestra como 78 %.

## Qué no incluye la calculadora

La calculadora trabaja con totales por tarifa. Dues Ledger guarda cada pago con su fecha, forma de pago y nota, así que el control de cuotas muestra por nombre quién ha pagado, quién ha pagado una parte y quién va con retraso. Añade el año fiscal que elijas, los socios archivados que pagaron durante el año y el informe en PDF y CSV para la junta.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/es/dues-collection-rate-calculator/
