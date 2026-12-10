# Changelog

## 1.3.0 – under acceptansprövning / acceptance testing pending

- Projektanknytning: prioriterad identifiering av aktivt projekt (uttryckligt val, chattens/uppgiftens sammanhang, ärendets/PR:ns repo, arbetskatalog), konflikter redovisas i stället för gissning.
- Agenten anknyter alltid till identifierat projekt och redovisar källa, version, läs- och skrivbehörighet separat; teknisk skrivrätt är inte mandat.
- Vägledning när projekt, konfiguration eller åtkomst saknas; fristående arbete fortsätter när uppgiften tillåter det.
- Nytt fält `working_memory.project_path`; äldre konfigurationer bakåtkompatibla.
- Klientoberoende användarinstruktion och korta klientanvisningar.
- Acceptanstester K01–K11.
- Ikon `assets/enslinje.svg` kopplad i plugin.json (com.openai: composerIcon, logo) och .codex-plugin (interface). Ej kopplad i .claude-plugin/plugin.json (fältet `icon` gäller enbart Anthropics katalog och flaggas som okänt av `claude plugin validate` 2.1.195), marketplace.json (fält saknas) eller agents/openai.yaml (sökvägsregel ej verifierad).
- Arbetsprincipernas normativa innehåll är oförändrat.

## 1.2.0 – under acceptansprövning / acceptance testing pending

- Enslinje som genomgående produkt- och skillnamn.
- Fristående distribution med medföljande principer.
- Valfritt, individuellt konfigurerat arbetsminne.
- Generaliserade acceptanstester och plattformsspecifika manifest.
- Ingen privat projekthistorik ingår.
