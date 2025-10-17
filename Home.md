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

![Estrutura em formato de Img](
<img width="1063" height="367" alt="estrutura" src="https://github.com/user-attachments/assets/8c136884-6a33-4ef6-8537-195093cc3bc7" />
url)

## Arquitetura **MVVM**:
- **Model**: `Item`
- **Repository**: `ItemRepository` (abstração) + `FirebaseItemRepository`
- **ViewModel**: `ItemListViewModel`, `NewItemViewModel`
- **View**: `ItemListPage`, `NewItemPage`, `ItemDetailPage`

