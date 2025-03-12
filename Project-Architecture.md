## Projektstruktur

travel-cost-evaluator/
│── src/                      # Kernlogik des Programms
│   ├── transportmittel/      # Transportmittel-Klassen
│   │   ├── auto.py
│   │   ├── bus.py
│   │   ├── fahrrad.py
│   │   ├── zug.py
│   ├── transportmittel_factory.py  # Factory Pattern zur Objekterzeugung
│   ├── reiseio.py            # CLI-Eingabe-Verarbeitung
│── tests/                    # Unit-Tests
│── cli_interface.py          # Interface für CLI
│── main.py                   # Einstiegspunkt
│── README.md                 # Dokumentation