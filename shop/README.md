# Shop-Modul-450

## Tests

```bash
cd shop
mvn test     # Unit-Tests (LB1)
mvn verify   # Unit-Tests und Integrationstests (LB2) gegen einen echten H2-Server
```

Die Integrationstests (`src/test/java/com/shop/integration/*IT.java`) setzen die Testfälle T-001 bis T-025 aus dem
Testkonzept `../doc/M450_LB2_INA24-28A_Weber_Kopp.docx` um. Jeder Test startet einen eigenen H2-Server-Prozess mit leerem
Datenverzeichnis. Testfälle, die einen dokumentierten Mangel aufdecken, schlagen fehl, bis der Mangel behoben ist.
Die Protokolle liegen danach in `target/failsafe-reports`.
