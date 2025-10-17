# NeighborhoodFinds (Achados do Bairro)

App Flutter para registrar e listar itens encontrados no bairro, com **foto**, **título**, **descrição** e **localização (GPS)**.  
Arquitetura **MVVM**. Persistência no **Cloud Firestore**.

---

## Requisitos

- Flutter 3.35.x (Dart 3.9.x)
- Android SDK (APIs 32–36)
- Emulador (Genymotion/AVD) ou dispositivo Android
- JDK 17+
- VS Code ou Android Studio
---

## Tecnologias

- **Flutter**
- **Provider** (injeção de dependência/estado)
- **Geolocator** (GPS)
- **Firebase**: `firebase_core`, **Cloud Firestore**

---

## Estrutura

lib/
├─ main.dart
├─ app_router.dart
└─ features/
└─ items/
├─ domain/
│ └─ item.dart
├─ data/
│ ├─ item_repository.dart # contrato
│ └─ firebase_item_repository.dart # Firestore (sem foto)
└─ presentation/
├─ item_list_viewmodel.dart # lista + distância
├─ new_item_viewmodel.dart # criar item + obter GPS
├─ item_list_page.dart # Home/Lista
├─ new_item_page.dart # Novo Item
└─ item_detail_page.dart # Detalhes + Abrir no Maps

## Arquitetura **MVVM**:
- **Model**: `Item`
- **Repository**: `ItemRepository` (abstração) + `FirebaseItemRepository`
- **ViewModel**: `ItemListViewModel`, `NewItemViewModel`
- **View**: `ItemListPage`, `NewItemPage`, `ItemDetailPage`

