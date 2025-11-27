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

<img width="1063" height="367" alt="estrutura" src="https://github.com/user-attachments/assets/8c136884-6a33-4ef6-8537-195093cc3bc7" />


## Arquitetura **MVVM**:
- **Model**: `Item, AppUser`
- **Repository**: `ItemRepository, FirebaseItemRepository, AuthRepository`
- **ViewModel**: `ItemListViewModel, NewItemViewModel, ItemCommentsViewModel, LoginViewModel, SignupViewModel, ProfileEditViewModel`
- **View**: `ItemListPage, NewItemPage, ItemDetailPage, LocationPickerPage, AuthGate, LoginPage, SignupPage, ProfilePage, ProfileEditPage`

## Sites e Apps Similares
- MissingX — software e portal de lost & found usado por aeroportos, hotéis e locais públicos; permite cadastrar itens achados e procurar por itens perdidos (tem site e app para parceiros). Bom quando perdeu algo em transporte/infraestrutura pública. 
- LostAndFound.com — site para publicar itens perdidos/encontrados e criar alertas. 
- LostFoundApp / Lost Property App — soluções comerciais com funcionalidades como reconhecimento de imagem e gerenciamento corporativo.


