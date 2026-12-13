---
layout: post
title: "Das Jahr im Code"
date: 2026-12-13 12:00
image: /assets/kellerverwaltung-1-dashboard.png
excerpt: "Die Kellerverwaltung brauchen wir täglich, die Rebbergverwaltung hat uns mehr Mühe gemacht als erwartet. Ein Rückblick auf das Coding-Jahr und was wir nächstes Jahr anders machen."
---

Im [letzten Beitrag]({% post_url 2026-12-13-im-fass %}) haben wir auf das Rebjahr zurückgeschaut. Jetzt ist der Code dran.

## Die Kellerverwaltung

Mit der [Kellerverwaltung]({% post_url 2026-06-28-schritt-2-kellerverwaltung %}) sind wir sehr zufrieden. Die App ist auf dem Telefon, und wir brauchen sie ständig: beim Einkaufen, beim Trinken, beim Suchen nach der passenden Flasche zum Essen.

<img src="{{ '/assets/kellerverwaltung-1-dashboard.png' | relative_url }}" alt="Dashboard der Kellerverwaltungs-App mit Flaschenzahl und Weinliste" width="300" style="display:block;margin:1.5rem auto">

*Die Kellerverwaltung im Alltag: Flaschen total, Sortenfilter, Weinliste.*

Eine Lücke ist uns erst im Gebrauch aufgefallen. In der Liste der möglichen Weinländer fehlten ursprünglich die Niederlande. Kein klassisches Weinland, aber eben eines, aus dem bei uns eine Flasche im Keller liegt. Bei einer selbstgebauten App muss man an dieser Stelle eben selber Hand anlegen.

<img src="{{ '/assets/netherlands.jpeg' | relative_url }}" alt="Weinformular der Kellerverwaltungs-App mit Land Netherlands, Produzent Wijngaard de Apostelhoeve, Pinot Gris 2025" width="300" style="display:block;margin:1.5rem auto">

*Inzwischen in der Liste: die Niederlande, mit einem Pinot Gris von der Apostelhoeve bei Maastricht.*

## Die Rebbergverwaltung

Gemischter ist die Bilanz bei der Rebbergverwaltung.

Sehr geholfen hat sie uns im Frühling, als wir neue Reben gepflanzt haben. Mit dem Inventar der Parzelle hatten wir jeden leeren und toten Stock auf der Karte und wussten, wo nachgepflanzt werden muss. Das Inventar selbst haben wir allerdings von Hand erstellt, aus den Videos hat es die KI nicht geschafft.

Weniger zufrieden sind wir mit dem [Trauben zählen]({% post_url 2026-07-05-schritt-3-trauben-zaehlen %}) aus Videos der Rebzeilen.

Das Filmen selbst hat sich als mühsam herausgestellt. Für unsere Parzelle brauchen wir rund 15 Minuten, Zeile für Zeile mit dem Telefon in der Hand. Dazu kommt, dass das Licht und das Gehtempo das Resultat beeinflussen: ein bewölkter Morgen und ein sonniger Nachmittag ergeben nicht dieselben Bilder, und wer schneller geht, liefert der KI weniger Material pro Stock.

Auch bei der Auswertung ist die KI inkonsistent. Zwei Videos derselben Zeile haben nicht zuverlässig dieselbe Zahl ergeben, und damit wird der Vergleich von Woche zu Woche schwierig.

Und dann ist da noch das grösste Problem: Gerade gegen Ende der Saison, wenn es am interessantesten wird, hängen [die Netze]({% post_url 2026-08-18-netz-ist-gespannt %}) über den Zeilen. Solange die Netze hingen, haben wir gar nicht mehr gefilmt, und so fehlen uns genau die Wochen vor der Lese.

## Was wir nächstes Jahr ausprobieren

Zwei Ideen beschäftigen uns:

* **Eine Drohne.** Von oben filmen statt Zeile für Zeile abzulaufen, mit gleicher Höhe, gleichem Tempo und, wenn wir den Zeitpunkt gut wählen, ähnlichem Licht.
* **Die alten Videos neu auswerten.** Die Aufnahmen von 2026 haben wir noch. Die Modelle entwickeln sich schnell weiter, und es wird spannend zu sehen, was die nächste Generation aus denselben Bildern herausholt.

Mehr dazu, sobald die Reben wieder austreiben.
