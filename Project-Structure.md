```
app
 ┣ 📂 core
 ┃ ┣ 📂 di
 ┃ ┃ ┣ 📜 DatabaseModule.kt
 ┃ ┃ ┣ 📜 .....
 ┃ ┃ ┗ 📜 ViewModelModule.kt
 ┃ ┣ 📂 manager
 ┃ ┃ ┗ 📜 ClipboardStateManager.kt
 ┃ ┣ 📂 navigation
 ┃ ┗ 📂 util
 ┣ 📂 data
 ┃ ┣ 📂 datasource
 ┃ ┣ 📂 dto
 ┃ ┣ 📂 local
 ┃ ┃ ┣ 📂 dao
 ┃ ┃ ┣ 📂 database
 ┃ ┃ ┗ 📂 entity
 ┃ ┣ 📂 mapper
 ┃ ┣ 📂 parser
 ┃ ┣ 📂 repository
 ┃ ┃ ┣ 📜 DevPriceHistoryRepositoryImpl.kt
 ┃ ┃ ┣ 📜 DevProductRepositoryImpl.kt
 ┃ ┃ ┣ 📜 DevUserConfigRepositoryImpl.kt
 ┃ ┃ ┣ 📜 FirestorePriceHistoryRepositoryImpl.kt
 ┃ ┃ ┣ 📜 FirestoreProductRepositoryImpl.kt
 ┃ ┃ ┗ 📜 FirestoreUserConfigRepositoryImpl.kt
 ┃ ┗ 📂 service
 ┃ ┃ ┗ 📜 MyFirebaseMessagingService.kt
 ┣ 📂 domain
 ┃ ┣ 📂 model
 ┃ ┃ ┣ 📜 Notification.kt
 ┃ ┃ ┣ 📜 PriceHistory.kt
 ┃ ┃ ┣ 📜 Product.kt
 ┃ ┃ ┣ 📜 UserConfig.kt
 ┃ ┃ ┗ 📜 ParsedProductData.kt
 ┃ ┣ 📂 parser
 ┃ ┣ 📂 repository
 ┃ ┗ 📂 usecase
 ┃ ┃ ┣ 📜 AddProductUseCase.kt
 ┃ ┃ ┣ 📜 DeleteProductUseCase.kt
 ┃ ┃ ┣ 📜 GetPriceHistoryUseCase.kt
 ┃ ┃ ┣ 📜 GetProductUseCase.kt
 ┃ ┃ ┣ 📜 GetProductsUseCase.kt
 ┃ ┃ ┣ 📜 SearchProductsUseCase.kt
 ┃ ┃ ┣ 📜 ToggleProductNotificationUseCase.kt
 ┃ ┃ ┗ 📜 UpdateTargetPriceUseCase.kt
 ┗ 📂 presentation
 ┃ ┣ 📂 component
 ┃ ┣ 📂 detail
 ┃ ┃ ┣ 📜 DetailAction.kt
 ┃ ┃ ┣ 📜 DetailEvent.kt
 ┃ ┃ ┣ 📜 DetailRoot.kt
 ┃ ┃ ┣ 📜 DetailScreen.kt
 ┃ ┃ ┣ 📜 DetailState.kt
 ┃ ┃ ┗ 📜 DetailViewModel.kt
 ┃ ┣ 📂 list
 ┃ ┃ ┣ 📜 ListAction.kt
 ┃ ┃ ┣ 📜 ListEvent.kt
 ┃ ┃ ┣ 📜 ListRoot.kt
 ┃ ┃ ┣ 📜 ListScreen.kt
 ┃ ┃ ┣ 📜 ListState.kt
 ┃ ┃ ┗ 📜 ListViewModel.kt
 ┃ ┗ 📜 MyApp.kt
```