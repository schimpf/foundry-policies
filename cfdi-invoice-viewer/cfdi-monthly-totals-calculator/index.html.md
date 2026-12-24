# CFDI monthly totals calculator: IVA, subtotal and total

> Free calculator for the monthly totals of CFDI 3.3 and 4.0 invoices. Enter issued and received invoices and get subtotal, IVA and total by type and currency.

- Web: https://werkalio.com/cfdi-invoice-viewer/cfdi-monthly-totals-calculator/
- App: CFDI Invoice Viewer, https://werkalio.com/cfdi-invoice-viewer/index.md
## Add up your CFDI invoices for one month

Enter one row for each CFDI of the month. Copy the SubTotal and Total attributes from the XML, and for the IVA add the Importe of each transferred tax with Impuesto 002. The calculator groups the rows by direction, type and currency, as described in [monthly IVA totals from CFDI invoices](../cfdi-monthly-iva-totals/). Everything runs in your browser. Nothing you type is sent anywhere.

<div id="cfdi-calc">
  <table>
    <thead>
      <tr>
        <th>Direction</th>
        <th>Type</th>
        <th>Currency</th>
        <th>Subtotal</th>
        <th>IVA</th>
        <th>Total</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="cfdi-rows"></tbody>
  </table>
  <p>
    <button type="button" id="cfdi-add">Add invoice</button>
    <button type="button" id="cfdi-clear">Clear all</button>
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
      '<td><select class="dir" aria-label="Direction">' +
      opt('issued', 'Issued', d.dir === 'issued') +
      opt('received', 'Received', d.dir === 'received') +
      opt('other', 'Neither (not mine)', d.dir === 'other') +
      '</select></td>' +
      '<td><select class="type" aria-label="Type">' +
      opt('I', 'I Ingreso', d.type === 'I') +
      opt('E', 'E Egreso (credit note)', d.type === 'E') +
      opt('N', 'N Nómina', d.type === 'N') +
      opt('P', 'P Pago', d.type === 'P') +
      opt('T', 'T Traslado', d.type === 'T') +
      '</select></td>' +
      '<td><input class="cur" aria-label="Currency" size="4" maxlength="3" value="' + (d.cur || 'MXN') + '"></td>' +
      '<td><input class="sub" aria-label="Subtotal" inputmode="decimal" size="12" value="' + (d.sub || '') + '"></td>' +
      '<td><input class="iva" aria-label="IVA" inputmode="decimal" size="10" value="' + (d.iva || '') + '"></td>' +
      '<td><input class="tot" aria-label="Total" inputmode="decimal" size="12" value="' + (d.tot || '') + '"></td>' +
      '<td><button type="button" class="del" aria-label="Remove row">Remove</button></td>';
    rows.appendChild(tr);
  }

  // Accepts 1160, 1,160.00, $1,160.00 and 1160,5; returns cents as an integer, or null.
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

  var KIND = { I: 'Invoices', E: 'Credit notes', N: 'Payroll' };
  var KIND_ORDER = { I: 0, E: 1, N: 2 };
  var DIR = { issued: 'Issued', received: 'Received' };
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
    if (errors) html += '<p>' + errors + ' row(s) have an amount that is not a number. Fix the marked fields.</p>';
    if (list.length) {
      html += '<table><thead><tr><th>Direction</th><th>Kind</th><th>Currency</th><th>Invoices</th>' +
        '<th>Subtotal</th><th>IVA</th><th>Total</th></tr></thead><tbody>';
      list.forEach(function (g) {
        html += '<tr><td>' + DIR[g.dir] + '</td><td>' + KIND[g.type] + '</td><td>' + esc(g.cur) + '</td><td>' +
          g.n + '</td><td>' + fmt(g.s) + '</td><td>' + fmt(g.v) + '</td><td>' + fmt(g.t) + '</td></tr>';
      });
      html += '</tbody></table>';
    } else if (!errors) {
      html += '<p>Add invoices to see the totals.</p>';
    }
    if (receipts) html += '<p>' + receipts + ' payment or transfer receipt(s) counted, no amounts added.</p>';
    if (unmatched) html += '<p>' + unmatched + ' invoice(s) not matched to you and left out of the sums.</p>';
    if (list.length) html += '<p>Credit notes are shown on their own line and are not subtracted. Currencies are never converted. Withheld IVA is not subtracted.</p>';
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

## How the calculator works

- Direction. Choose Issued when your RFC is the issuer of the invoice, and Received when it is the receiver. If your RFC is on both sides, choose Issued. Choose "Neither" for an invoice that is not yours. It is counted, but left out of the sums.
- Type. I is a normal invoice, E is a credit note on its own line, and N is payroll on its own line. P (Pago) and T (Traslado) are only counted as receipts, because the amounts were on the original invoice.
- Currency. Each currency gets its own line. Nothing is converted with TipoCambio.
- IVA. Enter the sum of the transferred IVA (Impuesto 002) from the Impuestos element of the XML. Do not enter the Total minus the SubTotal, which also includes withheld taxes and IEPS.
- Rounding. Amounts are added in cents, so there are no floating point errors.

The result is a working summary of your XML files. It is not a tax return, and the rules for when IVA counts in a given month are set by the tax law, so check them with your accountant.

## Skip the typing with CFDI Invoice Viewer

This page asks you to copy the numbers by hand. CFDI Invoice Viewer reads them from the XML for you. Enter your RFC once, import your CFDI 3.3 and 4.0 files or a SAT ZIP (see [how to open a CFDI XML file on Android](../open-cfdi-xml-file-on-android/)), and the Monthly totals screen shows subtotal, IVA and total for each month, split into issued and received, with credit notes, payroll and each foreign currency on their own lines. The fields it reads are explained in [CFDI XML fields, invoice types and the UUID check](../cfdi-xml-fields-and-types/).
