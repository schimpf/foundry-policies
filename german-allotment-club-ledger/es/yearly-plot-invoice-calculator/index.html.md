# Cuotas huerto: factura anual por parcela y socio

> Suma renta, derrama, cuota de socios, agua, electricidad y horas de trabajo en la factura anual de un arrendatario. Para el tesorero de huertos.

- Web: https://apps.schimpf.es/german-allotment-club-ledger/es/yearly-plot-invoice-calculator/
- App: Libro de caja asociación, https://apps.schimpf.es/german-allotment-club-ledger/es/index.md
## Cómo se calcula el total

El tesorero (Kassenwart) factura seis tipos de cargos en la factura anual. Cada uno se calcula por separado y luego se suman.

- Renta (Pacht): superficie de la parcela en m² × tarifa por m², o un importe fijo por parcela.
- Derrama (Umlage): un importe fijo por parcela.
- Agua y electricidad: precio por unidad × diferencia del contador, más una tarifa base opcional.
- Cuota de socios: un importe por socio.
- Importe por horas de trabajo comunitario: horas obligatorias menos horas trabajadas, por el importe de cada hora que falta.

Las tarifas conservan cuatro decimales durante el cálculo. Cada cargo se redondea una sola vez a céntimos enteros, hacia arriba en el punto medio.

La renta, la derrama, el agua y la electricidad pertenecen a la parcela. Si el socio tuvo la parcela menos de 12 meses, estos cuatro se multiplican por meses ÷ 12. La cuota de socios pertenece al socio y se cobra completa. Las horas obligatorias también se reducen según los meses con parcela y se redondean a media hora.

## Ejemplo

Una parcela de 340 m² con una tarifa de 0,3412 € por m², tenida todo el año:

| Cargo | Cálculo | Importe |
|---|---|---|
| Renta | 340 × 0,3412 € | 116,01 € |
| Derrama | fija | 25,00 € |
| Agua | 18,5 m³ × 4,20 € | 77,70 € |
| Electricidad | 240 kWh × 0,35 € + 12,00 € de tarifa base | 96,00 € |
| Cuota de socios | por socio | 30,00 € |
| Horas de trabajo comunitario | (10 h − 6,5 h) × 15,00 € | 52,50 € |
| Total | | 397,21 € |

Si el socio se quedó con la parcela en abril, la tiene 9 meses. La renta pasa a 87,01 € y los demás cargos de la parcela bajan igual. La cuota de socios sigue en 30,00 €.

## Lo que la calculadora no hace

- Muestra un arrendatario. Cuando la parcela cambia de manos, la app reparte cada cargo de la parcela entre los dos y da el resto de céntimos al último.
- No lee contadores. La app toma la lectura inicial y final de cada contador y avisa cuando una lectura final es menor que la inicial.
- No sigue los pagos. La app asigna cada pago a los cargos pendientes y lista quién ha pagado en parte.
- No crea la factura en PDF con tu IBAN.

An interactive calculator is on the web page: https://apps.schimpf.es/german-allotment-club-ledger/es/yearly-plot-invoice-calculator/
