# Erinnerung kommt nicht pünktlich auf Android: 5 Checks

> Fünf Checks entscheiden, ob eine Erinnerung auf Android pünktlich ertönt, und wie du jeden behebst: exakte Alarme, Akku und Autostart.

- Web: https://apps.schimpf.es/persistent-reminder-pro/de/persistent-reminder-not-going-off-android/
- App: Hartnäckige Erinnerung App, https://apps.schimpf.es/persistent-reminder-pro/de/index.md
Eine hartnäckige Erinnerung hilft nur, wenn der Alarm dich erreicht. Auf Android entscheiden darüber fünf Handy-Einstellungen. Diese Seite listet sie in der Reihenfolge, in der die App sie prüft, mit der Lösung für jede.

## Die fünf Checks

| Check | Was er prüft | Lösung |
|---|---|---|
| Benachrichtigungen | Die App darf Benachrichtigungen senden | Benachrichtigungen für die App erlauben |
| Exakte Alarme | Die App darf Alarme zu exakten Zeiten planen | Wecker und Erinnerungen für die App erlauben |
| Akku | Die App ist von der Akku-Optimierung ausgenommen | Akkunutzung auf unbeschränkt stellen oder Hintergrundnutzung erlauben |
| Autostart | Der Handyhersteller erlaubt der App den Start im Hintergrund | Autostart für die App einschalten |
| Erinnerungston | Der normale und der laute Benachrichtigungskanal sind an | Beide Kanäle in den Benachrichtigungseinstellungen der App einschalten |

Der Bereich Zuverlässigkeit in der App zeigt jeden Check als OK, Problem oder unbekannt und zählt, wie viele von 5 OK sind. Jede Zeile hat einen Link zur Lösung, der den passenden Systembildschirm öffnet.

## 1. Benachrichtigungen

Sind Benachrichtigungen aus, kann dich nichts alarmieren. Ab Android 13 fragt die App beim ersten Mal nach der Berechtigung. Hast du abgelehnt, öffne die Benachrichtigungseinstellungen der App und schalte sie ein.

## 2. Exakte Alarme

Ein exakter Alarm ertönt auf die Minute genau. Ohne diese Berechtigung kann Android den Alarm um mehrere Minuten verzögern, um Strom zu sparen. Ab Android 12 fragt die App die Berechtigung zur Laufzeit ab und weicht auf ungenaue Alarme aus, wenn sie fehlt. Der Link zur Lösung öffnet den Berechtigungsbildschirm für Alarme der App.

## 3. Akku-Optimierung

Wenn das Handy in den Tiefschlaf geht (Doze), wird die Hintergrundarbeit optimierter Apps pausiert. Nimmst du die App von der Optimierung aus, hält die Wiederholung ihren Zeitplan. Der Link zur Lösung öffnet die Liste der Akku-Optimierung.

## 4. Autostart bei manchen Handys

Manche Hersteller stoppen Hintergrund-Apps, wenn du Autostart nicht erlaubst. Die App behandelt diese Marken als Fälle für eine manuelle Prüfung: Xiaomi, Redmi, Poco, Huawei, Honor, Oppo, Realme, Vivo, OnePlus, Asus, Letv und Meizu.

Android bietet keine Möglichkeit, diese Einstellung auszulesen, deshalb zeigt der Bereich Zuverlässigkeit sie bei diesen Handys als unbekannt. Öffne den Link zur Lösung, suche die App in der Autostart-Liste und schalte sie ein. Für Marken ohne direkten Link öffnet die App die Systemseite mit den App-Details.

## 5. Erinnerungston

Die App nutzt zwei Benachrichtigungskanäle, einen für normale und einen für laute Alarme. Hast du einen der Kanäle in den Systemeinstellungen stummgeschaltet, kommen Alarme lautlos an. Beide müssen an sein, damit die laute Eskalationsstufe zu hören ist.

## Das Protokoll verpasster Alarme

Kommt ein Alarm zu spät, speichert die App den Grund. Diese Gründe kann sie nennen:

- Gerät im Tiefschlaf (Doze)
- Akku-Optimierung
- Benachrichtigungsberechtigung fehlt
- Berechtigung für exakte Alarme verweigert
- Benachrichtigungskanal aus
- Neustart des Handys
- Unbekannt

Öffne das Protokoll nach einem verspäteten Alarm und behebe den Check, auf den es verweist.

## Nach einem Neustart

Ein Neustart löscht geplante Alarme. Die App plant alle Erinnerungen neu, sobald das Handy startet, ein Neustart beendet die Wiederholung also nicht.

## Ein Testlauf

1. Öffne den Bereich Zuverlässigkeit und behebe jede Zeile, die nicht OK ist.
2. Lege eine Erinnerung in 2 Minuten an, zum Beispiel mit dem Satz "Test in 2 Min". Siehe [Sätze für die Schnelleingabe](../nag-reminder-quick-add-phrases/).
3. Sperre das Handy und warte.
4. Prüfe, ob der Alarm pünktlich kommt, und tippe dann auf dem Sperrbildschirm auf Erledigt.

Kommt der Alarm zu spät, lies das Protokoll verpasster Alarme. Wie die Wiederholung beim Warten schneller wird, zeigt das [Diagramm für eskalierende Erinnerungen](../escalating-reminder-gap-chart/).
