# Calculadora de totales mensuales CFDI: IVA y total

> Calculadora gratis de totales mensuales de facturas CFDI 3.3 y 4.0. Captura emitidas y recibidas y obtén subtotal, IVA y total por tipo y moneda.

- Web: https://werkalio.com/cfdi-invoice-viewer/es/cfdi-monthly-totals-calculator/
- App: CFDI Viewer: Visor CFDI, https://werkalio.com/cfdi-invoice-viewer/es/index.md
## Suma tus facturas CFDI de un mes

Captura una fila por cada CFDI del mes. Copia los atributos SubTotal y Total del XML y, para el IVA, suma el Importe de cada impuesto trasladado con Impuesto 002. La calculadora agrupa las filas por dirección, tipo y moneda, como se explica en [totales mensuales de IVA de tus facturas CFDI](../cfdi-monthly-iva-totals/). Todo se ejecuta en tu navegador. Nada de lo que escribes se envía a ningún sitio.

<div id="cfdi-calc">
  <table>
    <thead>
      <tr>
        <th>Dirección</th>
        <th>Tipo</th>
        <th>Moneda</th>
        <th>Subtotal</th>
        <th>IVA</th>
        <th>Total</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="cfdi-rows"></tbody>
  </table>
  <p>
    <button type="button" id="cfdi-add">Agregar factura</button>
    <button type="button" id="cfdi-clear">Borrar todo</button>
  </p>
  <div id="cfdi-result" aria-live="polite"></div>
</div>

<script>
(function () {
  var rows = document.getElementById('cfdi-rows');
  var result = document.getElementById('cfdi-result');

  function opt(value, label, sel) {
    return '<option value="' + value + '"' + (sel ? ' selected' : '') + '>' + label + '</option>';
  }

  function addRow(d) {
    d = d || {};
    var tr = document.createElement('tr');
    tr.innerHTML =
      '<td><select class="dir" aria-label="Dirección">' +
      opt('issued', 'Emitida', d.dir === 'issued') +
      opt('received', 'Recibida', d.dir === 'received') +
      opt('other', 'Ninguna (no es mía)', d.dir === 'other') +
      '</select></td>' +
      '<td><select class="type" aria-label="Tipo">' +
      opt('I', 'I Ingreso', d.type === 'I') +
      opt('E', 'E Egreso (nota de crédito)', d.type === 'E') +
      opt('N', 'N Nómina', d.type === 'N') +
      opt('P', 'P Pago', d.type === 'P') +
      opt('T', 'T Traslado', d.type === 'T') +
      '</select></td>' +
      '<td><input class="cur" aria-label="Moneda" size="4" maxlength="3" value="' + (d.cur || 'MXN') + '"></td>' +
      '<td><input class="sub" aria-label="Subtotal" inputmode="decimal" size="12" value="' + (d.sub || '') + '"></td>' +
      '<td><input class="iva" aria-label="IVA" inputmode="decimal" size="10" value="' + (d.iva || '') + '"></td>' +
      '<td><input class="tot" aria-label="Total" inputmode="decimal" size="12" value="' + (d.tot || '') + '"></td>' +
      '<td><button type="button" class="del" aria-label="Quitar fila">Quitar</button></td>';
    rows.appendChild(tr);
  }

  // Accepts 1160, 1,160.00, 1.160,00, $1,160.00 and 1160,5; returns cents as an integer, or null.
  function toCents(text) {
    var t = String(text).trim().replace(/^\$/, '').replace(/\s/g, '');
    if (t === '') return 0;
    if (!/^-?[0-9][0-9.,]*$/.test(t)) return null;
    var hasDot = t.indexOf('.') >= 0, hasComma = t.indexOf(',') >= 0;
    function seps(s, sep) {
      var parts = s.split(sep).slice(1);
      var all3 = parts.every(function (p) { return p.length === 3; });
      if (all3) return s.split(sep).join('');
      if (parts.length === 1) return s.replace(sep, '.');
      return null;
    }
    var n;
    if (hasDot && hasComma) {
      n = t.lastIndexOf('.') > t.lastIndexOf(',') ? t.replace(/,/g, '') : t.replace(/\./g, '').replace(',', '.');
    } else if (hasComma) {
      n = seps(t, ',');
    } else if (t.split('.').length > 2) {
      n = seps(t, '.');
    } else {
      n = t;
    }
    if (n === null || !/^-?[0-9]+(\.[0-9]+)?$/.test(n)) return null;
    var neg = n.charAt(0) === '-';
    if (neg) n = n.slice(1);
    var p = n.split('.');
    var frac = ((p[1] || '') + '00').slice(0, 2);
    var round = (p[1] || '').length > 2 && p[1].charAt(2) >= '5' ? 1 : 0; // half up, as the app does
    var cents = parseInt(p[0], 10) * 100 + parseInt(frac, 10) + round;
    return neg ? -cents : cents;
  }

  // Mexican format: 1,160.00
  function fmt(cents) {
    var neg = cents < 0;
    var a = Math.abs(cents);
    var whole = String(Math.floor(a / 100)).replace(/\B(?=(\d{3})+(?!\d))/g, ',');
    var f = String(a % 100);
    return (neg ? '-' : '') + whole + '.' + (f.length < 2 ? '0' + f : f);
  }

  function esc(s) {
    return s.replace(/[&<>"]/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c];
    });
  }

  var KIND = { I: 'Facturas', E: 'Notas de crédito', N: 'Nómina' };
  var KIND_ORDER = { I: 0, E: 1, N: 2 };
  var DIR = { issued: 'Emitidas', received: 'Recibidas' };
  var DIR_ORDER = { issued: 0, received: 1 };

  function calc() {
    var groups = {}, unmatched = 0, receipts = 0, errors = 0, empty = true;
    Array.prototype.forEach.call(rows.children, function (tr) {
      var dir = tr.querySelector('.dir').value;
      var type = tr.querySelector('.type').value;
      var cur = (tr.querySelector('.cur').value.trim().toUpperCase()) || 'MXN';
      var s = toCents(tr.querySelector('.sub').value);
      var v = toCents(tr.querySelector('.iva').value);
      var t = toCents(tr.querySelector('.tot').value);
      [['.sub', s], ['.iva', v], ['.tot', t]].forEach(function (x) {
        tr.querySelector(x[0]).style.outline = x[1] === null ? '2px solid #c00' : '';
      });
      if (s === null || v === null || t === null) { errors++; return; }
      empty = false;
      if (dir === 'other') { unmatched++; return; }
      if (type === 'P' || type === 'T') { receipts++; return; }
      var key = dir + '|' + type + '|' + cur;
      var g = groups[key] || (groups[key] = { dir: dir, type: type, cur: cur, n: 0, s: 0, v: 0, t: 0 });
      g.n++; g.s += s; g.v += v; g.t += t;
    });

    var list = Object.keys(groups).map(function (k) { return groups[k]; });
    list.sort(function (a, b) {
      return (a.cur !== 'MXN') - (b.cur !== 'MXN') ||
        (a.cur < b.cur ? -1 : a.cur > b.cur ? 1 : 0) ||
        KIND_ORDER[a.type] - KIND_ORDER[b.type] ||
        DIR_ORDER[a.dir] - DIR_ORDER[b.dir];
    });

    var html = '';
    if (errors) html += '<p>' + errors + ' fila(s) tienen un importe que no es un número. Corrige los campos marcados.</p>';
    if (list.length) {
      html += '<table><thead><tr><th>Dirección</th><th>Clase</th><th>Moneda</th><th>Facturas</th>' +
        '<th>Subtotal</th><th>IVA</th><th>Total</th></tr></thead><tbody>';
      list.forEach(function (g) {
        html += '<tr><td>' + DIR[g.dir] + '</td><td>' + KIND[g.type] + '</td><td>' + esc(g.cur) + '</td><td>' +
          g.n + '</td><td>' + fmt(g.s) + '</td><td>' + fmt(g.v) + '</td><td>' + fmt(g.t) + '</td></tr>';
      });
      html += '</tbody></table>';
    } else if (!errors) {
      html += '<p>Agrega facturas para ver los totales.</p>';
    }
    if (receipts) html += '<p>' + receipts + ' comprobante(s) de pago o traslado contados, sin sumar importes.</p>';
    if (unmatched) html += '<p>' + unmatched + ' factura(s) no asignadas a ti y fuera de las sumas.</p>';
    if (list.length) html += '<p>Las notas de crédito van en su propia línea y no se restan. Las monedas nunca se convierten. El IVA retenido no se resta.</p>';
    result.innerHTML = html;
  }

  document.getElementById('cfdi-add').addEventListener('click', function () { addRow(); calc(); });
  document.getElementById('cfdi-clear').addEventListener('click', function () { rows.innerHTML = ''; addRow(); calc(); });
  rows.addEventListener('input', calc);
  rows.addEventListener('change', calc);
  rows.addEventListener('click', function (e) {
    if (e.target.classList.contains('del')) {
      e.target.closest('tr').remove();
      if (!rows.children.length) addRow();
      calc();
    }
  });

  addRow({ dir: 'issued', type: 'I', cur: 'MXN', sub: '10,000.00', iva: '1,600.00', tot: '11,600.00' });
  addRow({ dir: 'received', type: 'I', cur: 'MXN', sub: '3,000.00', iva: '480.00', tot: '3,480.00' });
  addRow({ dir: 'issued', type: 'E', cur: 'MXN', sub: '1,000.00', iva: '160.00', tot: '1,160.00' });
  calc();
})();
</script>

## Cómo funciona la calculadora

- Dirección. Elige Emitida cuando tu RFC es el emisor de la factura y Recibida cuando es el receptor. Si tu RFC está en los dos lados, elige Emitida. Elige "Ninguna" para una factura que no es tuya. Se cuenta, pero queda fuera de las sumas.
- Tipo. I es una factura normal, E es una nota de crédito en su propia línea y N es nómina en su propia línea. P (Pago) y T (Traslado) solo se cuentan como comprobantes, porque los importes ya estaban en la factura original.
- Moneda. Cada moneda tiene su propia línea. No se convierte nada con TipoCambio.
- IVA. Captura la suma del IVA trasladado (Impuesto 002) del elemento Impuestos del XML. No captures el Total menos el SubTotal, porque esa diferencia incluye también los impuestos retenidos y el IEPS.
- Redondeo. Los importes se suman en centavos, así que no hay errores de punto flotante.

El resultado es un resumen de trabajo de tus archivos XML. No es una declaración de impuestos, y en qué mes cuenta el IVA lo fija la ley fiscal, así que consúltalo con tu contador.

## Sin teclear con CFDI Invoice Viewer

En esta página tienes que copiar los números a mano. CFDI Invoice Viewer los lee del XML por ti. Captura tu RFC una vez, importa tus archivos CFDI 3.3 y 4.0 o un ZIP del SAT (mira [cómo abrir un XML CFDI en Android](../open-cfdi-xml-file-on-android/)), y la pantalla Totales del mes muestra subtotal, IVA y total de cada mes, separados en emitidas y recibidas, con las notas de crédito, la nómina y cada moneda extranjera en su propia línea. Los campos que lee la app se explican en [campos del XML CFDI, tipos de comprobante y verificación del UUID](../cfdi-xml-fields-and-types/).
