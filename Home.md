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
├─ main.dart     # boot do app, dispara o carregamento da lista / exibe, tem o estado e a lógica da tela, busca/salva dados - MvvM.
├─ app_router.dart                           # configuração das rotas das páginas do app
├─ firebase_options.dart                     # configuração para conectar com firebase
└─ features/
   └─ items/
      ├─ data/
      │ ├─ item_repository.dart              # salvamento no localStorange primeira versão antes de implementar o código com firebase
      │ └─ firebase_item_repository.dart     # Firestore salvando dados no banco
      ├─ domain/
      │ └─ item.dart                         # classe da estrutura dos itens
      └─ presentation/
         ├─ item_list_viewmodel.dart         # lista + distância
         ├─ new_item_viewmodel.dart          # criar item e pega a localização do GPS automatico
         ├─ item_list_page.dart              # Home/Lista
         ├─ new_item_page.dart               # Novo Item
         └─ item_detail_page.dart            # Detalhes do item e possibilidade de abrir no Maps a localização

## Arquitetura **MVVM**:
- **Model**: `Item`
- **Repository**: `ItemRepository` (abstração) + `FirebaseItemRepository`
- **ViewModel**: `ItemListViewModel`, `NewItemViewModel`
- **View**: `ItemListPage`, `NewItemPage`, `ItemDetailPage`

