# CFDI Rechner für Monatssummen: IVA und Gesamtbetrag

> Kostenloser Rechner für die Monatssummen mexikanischer CFDI 3.3 und 4.0 Rechnungen: Zwischensumme, IVA und Gesamtbetrag nach Typ und Währung.

- Web: https://werkalio.com/cfdi-invoice-viewer/de/cfdi-monthly-totals-calculator/
- App: CFDI Viewer: CFDI Betrachter, https://werkalio.com/cfdi-invoice-viewer/de/index.md
## CFDI Rechnungen eines Monats addieren

Tragen Sie für jedes CFDI des Monats eine Zeile ein. Übernehmen Sie die Attribute SubTotal und Total aus dem XML, und addieren Sie für die IVA den Importe jeder übertragenen Steuer mit Impuesto 002. Der Rechner gruppiert die Zeilen nach Richtung, Typ und Währung, wie in [CFDI Monatssummen und IVA berechnen](../cfdi-monthly-iva-totals/) beschrieben. Alles läuft in Ihrem Browser. Was Sie eingeben, wird nirgendwohin gesendet.

<div id="cfdi-calc">
  <table>
    <thead>
      <tr>
        <th>Richtung</th>
        <th>Typ</th>
        <th>Währung</th>
        <th>Zwischensumme</th>
        <th>IVA</th>
        <th>Gesamtbetrag</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="cfdi-rows"></tbody>
  </table>
  <p>
    <button type="button" id="cfdi-add">Rechnung hinzufügen</button>
    <button type="button" id="cfdi-clear">Alles löschen</button>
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
      '<td><select class="dir" aria-label="Richtung">' +
      opt('issued', 'Ausgestellt', d.dir === 'issued') +
      opt('received', 'Erhalten', d.dir === 'received') +
      opt('other', 'Keins von beiden (nicht meine)', d.dir === 'other') +
      '</select></td>' +
      '<td><select class="type" aria-label="Typ">' +
      opt('I', 'I Ingreso', d.type === 'I') +
      opt('E', 'E Egreso (Gutschrift)', d.type === 'E') +
      opt('N', 'N Nómina', d.type === 'N') +
      opt('P', 'P Pago', d.type === 'P') +
      opt('T', 'T Traslado', d.type === 'T') +
      '</select></td>' +
      '<td><input class="cur" aria-label="Währung" size="4" maxlength="3" value="' + (d.cur || 'MXN') + '"></td>' +
      '<td><input class="sub" aria-label="Zwischensumme" inputmode="decimal" size="12" value="' + (d.sub || '') + '"></td>' +
      '<td><input class="iva" aria-label="IVA" inputmode="decimal" size="10" value="' + (d.iva || '') + '"></td>' +
      '<td><input class="tot" aria-label="Gesamtbetrag" inputmode="decimal" size="12" value="' + (d.tot || '') + '"></td>' +
      '<td><button type="button" class="del" aria-label="Zeile entfernen">Entfernen</button></td>';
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

  // German format: 1.160,00
  function fmt(cents) {
    var neg = cents < 0;
    var a = Math.abs(cents);
    var whole = String(Math.floor(a / 100)).replace(/\B(?=(\d{3})+(?!\d))/g, '.');
    var f = String(a % 100);
    return (neg ? '-' : '') + whole + ',' + (f.length < 2 ? '0' + f : f);
  }

  function esc(s) {
    return s.replace(/[&<>"]/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c];
    });
  }

  var KIND = { I: 'Rechnungen', E: 'Gutschriften', N: 'Lohnabrechnungen' };
  var KIND_ORDER = { I: 0, E: 1, N: 2 };
  var DIR = { issued: 'Ausgestellt', received: 'Erhalten' };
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
    if (errors) html += '<p>' + errors + ' Zeile(n) enthalten einen Betrag, der keine Zahl ist. Korrigieren Sie die markierten Felder.</p>';
    if (list.length) {
      html += '<table><thead><tr><th>Richtung</th><th>Art</th><th>Währung</th><th>Rechnungen</th>' +
        '<th>Zwischensumme</th><th>IVA</th><th>Gesamtbetrag</th></tr></thead><tbody>';
      list.forEach(function (g) {
        html += '<tr><td>' + DIR[g.dir] + '</td><td>' + KIND[g.type] + '</td><td>' + esc(g.cur) + '</td><td>' +
          g.n + '</td><td>' + fmt(g.s) + '</td><td>' + fmt(g.v) + '</td><td>' + fmt(g.t) + '</td></tr>';
      });
      html += '</tbody></table>';
    } else if (!errors) {
      html += '<p>Fügen Sie Rechnungen hinzu, um die Summen zu sehen.</p>';
    }
    if (receipts) html += '<p>' + receipts + ' Zahlungs- oder Transportbeleg(e) gezählt, keine Beträge addiert.</p>';
    if (unmatched) html += '<p>' + unmatched + ' Rechnung(en) nicht Ihnen zugeordnet und aus den Summen herausgelassen.</p>';
    if (list.length) html += '<p>Gutschriften stehen in einer eigenen Zeile und werden nicht abgezogen. Währungen werden nie umgerechnet. Einbehaltene IVA wird nicht abgezogen.</p>';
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

  addRow({ dir: 'issued', type: 'I', cur: 'MXN', sub: '10.000,00', iva: '1.600,00', tot: '11.600,00' });
  addRow({ dir: 'received', type: 'I', cur: 'MXN', sub: '3.000,00', iva: '480,00', tot: '3.480,00' });
  addRow({ dir: 'issued', type: 'E', cur: 'MXN', sub: '1.000,00', iva: '160,00', tot: '1.160,00' });
  calc();
})();
</script>

## So funktioniert der Rechner

- Richtung. Wählen Sie „Ausgestellt“, wenn Ihr RFC der Aussteller der Rechnung ist, und „Erhalten“, wenn er der Empfänger ist. Steht Ihr RFC auf beiden Seiten, wählen Sie „Ausgestellt“. Wählen Sie „Keins von beiden“ für eine Rechnung, die nicht Ihnen gehört. Sie wird gezählt, bleibt aber außerhalb der Summen.
- Typ. I ist eine normale Rechnung, E ist eine Gutschrift in eigener Zeile, und N ist eine Lohnabrechnung in eigener Zeile. P (Pago) und T (Traslado) werden nur als Belege gezählt, weil die Beträge schon auf der ursprünglichen Rechnung standen.
- Währung. Jede Währung bekommt eine eigene Zeile. Mit TipoCambio (dem Wechselkurs) wird nichts umgerechnet.
- IVA. Tragen Sie die Summe der übertragenen IVA (Impuesto 002) aus dem Element Impuestos des XML ein. Tragen Sie nicht Total minus SubTotal ein, denn diese Differenz enthält auch einbehaltene Steuern und die IEPS.
- Rundung. Beträge werden in Cent addiert, deshalb gibt es keine Gleitkommafehler.

Das Ergebnis ist eine Arbeitsübersicht Ihrer XML-Dateien. Es ist keine Steuererklärung, und in welchem Monat die IVA zählt, bestimmt das Steuerrecht. Klären Sie das mit Ihrem Buchhalter.

## Ohne Tippen mit CFDI Invoice Viewer

Auf dieser Seite müssen Sie die Zahlen von Hand übernehmen. CFDI Invoice Viewer liest sie für Sie aus dem XML. Tragen Sie Ihren RFC einmal ein, importieren Sie Ihre CFDI 3.3 und 4.0 Dateien oder eine SAT-ZIP-Datei (siehe [CFDI XML Datei auf Android öffnen](../open-cfdi-xml-file-on-android/)), und der Bildschirm „Monthly totals“ zeigt Zwischensumme, IVA und Gesamtbetrag für jeden Monat, getrennt nach ausgestellt und erhalten, mit Gutschriften, Lohnabrechnungen und jeder Fremdwährung in eigenen Zeilen. Die Felder, die die App liest, erklärt [CFDI XML Felder, Rechnungstypen und UUID-Prüfung](../cfdi-xml-fields-and-types/).
