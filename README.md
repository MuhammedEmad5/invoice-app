# Invoice App (InvoiceF)

A Flutter invoicing and accounting setup app that runs on mobile and desktop. It manages companies, branches, units, banks and billing options, and generates PDF invoices. The app is bilingual (Arabic and English) and works offline with a local database.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Bloc](https://img.shields.io/badge/State-Bloc-13B9FD?style=flat)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-555)

## Features

- **Company setup:** companies, branches, company units and units of measure
- **Finance options:** banks, accounting options and bill-type options per company
- **Users and devices:** user options and device options
- **Invoices:** PDF generation and in-app PDF viewing with Syncfusion
- **Data grids:** sortable, exportable tables for large lists
- **Offline first:** local SQLite storage (with `sqflite_common_ffi` for desktop)
- **Localization:** Arabic and English (RTL support) with `flutter_localizations` and ARB files

## Tech stack

| Area | Packages |
|---|---|
| State management | `flutter_bloc` |
| Dependency injection | `get_it` |
| Networking | `dio`, `pretty_dio_logger` |
| Models and codegen | `freezed`, `json_serializable`, `auto_mappr` |
| Local storage | `sqflite`, `sqflite_common_ffi`, `shared_preferences` |
| PDF and tables | `syncfusion_flutter_pdf`, `syncfusion_flutter_pdfviewer`, `syncfusion_flutter_datagrid` |

## Architecture

Feature-first clean architecture:

```
lib/
├── core/            # shared blocs, data layer, navigation, utils
├── features/
│   ├── configuration/   # company, branch, banks, units, options...
│   └── shared/          # DI setup, home models, shared views and widgets
└── l10n/            # app_ar.arb, app_en.arb
```

## Getting started

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

---

Built by [Mohamed Emad](https://github.com/MuhammedEmad5), Senior Flutter Developer.
