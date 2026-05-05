# ☀️ Automatizácia predajného procesu fotovoltiky (AI + Odoo)

Tento projekt predstavuje architektonický návrh pre plnú automatizáciu predaja fotovoltických systémov na kľúč s cieľom implementácie do augusta 2026.

---

## 🎯 Koncepcia a vízia
Cieľom je vytvoriť plynulý, estetický a vysoko efektívny proces, v ktorom AI agent preberá úlohu obchodníka. Dôraz sa kladie na profesionálny prístup k zákazníkovi (oslovenie "Vy"), rýchlosť odozvy a technologickú presnosť.

## 🏗 Architektúra riešenia
```mermaid
graph TD
    A[Lead importovaný do Odoo] --> B{AI Predajný Asistent}
    B --> C[Personalizovaná komunikácia: WhatsApp/Web]
    B --> D[Analýza strechy: Google Solar API]
    D --> E[Výpočet návratnosti a technický návrh]
    E --> F[Generovanie ponuky v Odoo]
    F --> G[Digitálny podpis zmluvy: Odoo Sign]
    G --> H[Automatická fakturácia a platba]
```
🛠 Technologický stack
Centrálny systém: Odoo 19 (správa leadov, skladové zásoby, fakturácia).

AI Engine: GPT-4o / Claude 3.5 (spracovanie prirodzeného jazyka a logika predaja).

Geospatial Data: Google Solar API (automatické zameranie a analýza osvitu nehnuteľnosti).

Integrácia: n8n.io / Make (prepojenie API vrstiev v reálnom čase).

💎 Kľúčové prínosy pre zákazníka
Estetika a pokoj: Zákazník prechádza procesom bez nátlaku, v čase, ktorý mu vyhovuje, s vizuálne atraktívnymi podkladmi.

Dostupnosť 24/7: Okamžitá kvalifikácia a vypracovanie ponuky bez čakania na obchodníka.

Transparentnosť: Presné dáta z technickej analýzy priamo v rozhraní bot-a.

Vypracované ako zadanie pre výberové konanie. Termín spustenia: 08/2026.
