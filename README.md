# Mein-erstes-Repository-auf-GitHub
# Hier gebe ich Daten über meiner Person ein. Bin 52, sehen aber wie 35 aus.
Lass uns mal schauen, was das Ding kann

## Beschaffungsprozess

```mermaid
flowchart TD
    A[Beschaffungsbedarf<br/>(Dokumentart)] --> B{Vertragsart?}
    B -->|Rahmenvertrag| C_RV[Pfad RV]
    B -->|Normaler Vertrag / Kein Vertrag| C_NR[Pfad ohne RV]

    %% --- RV-Pfad ---
    C_RV --> D_RV{Angebotssumme ≤ 500 €?}
    D_RV -->|Ja| E0[Kein WF angeboten<br/>Einzelvergabe zulässig<br/>Dokumentation Wirtschaftlichkeit]
    D_RV -->|Nein| F_RV{WF nötig? (System prüft UB)}
    F_RV -->|Ja| G0{RPA Schritt optional?<br/>(„zur Kenntnis“)}
    G0 -->|Ja| G1[RPA: zur Kenntnis]
    G0 -->|Nein| H0[—]
    G1 --> H1[Vier-Augen-Prinzip]
    H0 --> H1
    H1 --> I0[Meldung an SB:<br/>„Auftrag kann erteilt werden“]
    F_RV -->|Nein| E0

    %% --- Pfad ohne RV ---
    C_NR --> D_NR{Angebotssumme ≤ 500 €?}
    D_NR -->|Ja| E1[Kein WF angeboten<br/>Einzelvergabe zulässig<br/>Dokumentation Wirtschaftlichkeit]
    D_NR -->|Nein| E_NR{Vergleich mit UB SB}
    E_NR -->|Summe ≤ UB SB (UB>500 ≤5.000)| F1[Vier-Augen-Prinzip]
    F1 --> F2[Meldung an SB:<br/>„Auftrag kann erteilt werden“]

    E_NR -->|Summe > UB SB (UB>5.000 ≤10.000)| G2[Vier-Augen-Prinzip]
    G2 --> G3[Genehmigung: stellv. Amtsleitung<br/>(UB ≤ 10.000)]
    G3 --> G4[Meldung an SB:<br/>„erteilen“ oder „storniert“]

    E_NR -->|Summe > UB stv. AL (UB>10.000 ≤15.000)| H2{Rahmenvertrag?}
    H2 -->|Ja| H2a[Vier-Augen-Prinzip]
    H2a --> H2b[Genehmigung: Amtsleitung<br/>(UB ≤ 15.000)]
    H2b --> H2c[Meldung an SB:<br/>„erteilen“ oder „storniert“]
    H2 -->|Nein| H3[Vier-Augen-Prinzip]
    H3 --> H4[Genehmigung: Amtsleitung<br/>(UB ≤ 15.000)]
    H4 --> H5[Meldung an SB:<br/>„erteilen“ oder „storniert“]

    %% Oberhalb 15k
    C_NR --> Z0[Bei Summen > 15.000 €<br/>→ Vergabeverfahren einleiten]
    C_RV --> Z0a[Bei Summen > 15.000 €<br/>→ Vergabeverfahren einleiten]
```
