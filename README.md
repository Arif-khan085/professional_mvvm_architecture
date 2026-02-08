# professional_mvvm_architecture

lib/
│
├── main.dart
│
├── app/
│   ├── routes/
│   │   ├── app_pages.dart
│   │   └── app_routes.dart
│   │
│   ├── theme/
│   │   ├── app_theme.dart
│   │   ├── app_colors.dart
│   │   └── app_text_styles.dart
│   │
│   ├── constants/
│   │   ├── app_strings.dart
│   │   └── app_assets.dart
│   │
│   └── config/
│       └── app_config.dart
│
├── data/
│   ├── models/
│   │   └── pdf_model.dart
│   │
│   ├── services/
│   │   ├── pdf_service.dart
│   │   ├── storage_service.dart
│   │   ├── ad_service.dart
│   │   └── permission_service.dart
│   │
│   └── repositories/
│       └── pdf_repository.dart
│
├── modules/
│   ├── splash/
│   │   ├── splash_view.dart
│   │   ├── splash_viewmodel.dart
│   │   ├── splash_binding.dart
│   │   └── widgets/
│   │       └── splash_logo.dart
│   │
│   ├── home/
│   │   ├── home_view.dart
│   │   ├── home_viewmodel.dart
│   │   ├── home_binding.dart
│   │   └── widgets/
│   │       └── home_card.dart
│   │
│   ├── convert/
│   │   ├── convert_view.dart
│   │   ├── convert_viewmodel.dart
│   │   ├── convert_binding.dart
│   │   └── widgets/
│   │       ├── image_preview.dart
│   │       └── convert_button.dart
│   │
│   ├── history/
│   │   ├── history_view.dart
│   │   ├── history_viewmodel.dart
│   │   ├── history_binding.dart
│   │
│   └── settings/
│       ├── settings_view.dart
│       ├── settings_viewmodel.dart
│       └── settings_binding.dart
│
├── shared/
│   ├── widgets/
│   │   ├── custom_button.dart
│   │   ├── custom_appbar.dart
│   │   ├── loading_widget.dart
│   │   └── empty_state_widget.dart
│   │
│   ├── utils/
│   │   ├── date_utils.dart
│   │   ├── file_utils.dart
│   │   ├── validation_utils.dart
│   │   └── extensions.dart
│   │
│   └── mixins/
│       └── snackbar_mixin.dart
│
└── l10n/
    └── translations.dart
