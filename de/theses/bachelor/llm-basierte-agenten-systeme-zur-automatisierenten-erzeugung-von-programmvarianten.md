---
title: "LLM-basierte Agenten-Systeme zur automatisierten Erzeugung von Programmvarianten"
year: 2026
month: 9
---

# LLM-basierte Agenten-Systeme zur automatisierten Erzeugung von Programmvarianten

**Bachelorarbeit** (abgeschlossen 2026)

Erstbetreuer: [Prof. Dr. Malte Lochau](/de/team/malte-lochau/)

Zweitbetreuer: [M. Sc. Evelyn Rühl](/de/team/evelyn-ruehl/)

**Beschreibung**

Der Einsatz LLM-basierter Agentensysteme zur automatisierten Erzeugung von Programmvarianten in konfigurierbaren Softwaresystemen stellt eine offene Forschungsfrage dar. Die Suche nach einer geeigneten Feature-Konfiguration ist aufgrund des exponentiell wachsenden Konfigurationsraums bei steigender Anzahl von Features aufwendig, sodass ein Brute-Force-Ansatz nicht praktikabel ist. Diese Arbeit untersucht daher, inwieweit ein LLM-basiertes Agentensystem unter Verwendung von drei unterschiedlichen LLMs automatisiert geeignete Feature-Konfigurationen finden und daraus Programmvarianten erzeugen kann, die ein vorgegebenes Zielverhalten erfüllen. Der entwickelte iterative Workflow für das Agentensystem umfasst die Lokalisierung relevanter Features, die Anpassung der Feature-Konfiguration sowie die anschließende Validierung der erzeugten Programmvariante. Die Struktur des Workflows weist dabei Parallelen zu testbasierten Verfahren des Automatic Program Repair auf. Die Ergebnisse der Testausführung dienen als Feedback für weitere Anpassungen. Die Evaluation anhand von drei Benchmark-Systemen für Software-Produktlinien zeigt, dass die beiden cloudbasierten LLMs GPT-5.6 Luna und GPT-5.6 Terra nahezu durchgehend Programmvarianten erzeugen, die alle vorgegebenen Tests der jeweiligen Zielvariante bestehen. Das lokal ausgeführte Qwen3.5-9B erreicht im Vergleich deutlich geringere Erfolgsraten. Auch wenn die erwartete Feature-Konfiguration deutlich seltener exakt erreicht wird, nähern sich die erzeugten Varianten insbesondere bei den cloudbasierten LLMs häufig der erwarteten Programmvariante an. Die Ergebnisse zeigen damit das Potenzial LLM-basierter Agentensysteme für die automatisierte Erzeugung von Programmvarianten.

---

[⇐ Zurück zur Übersicht der Abschlussarbeiten](/de/theses/)
