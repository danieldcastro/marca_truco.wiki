### **📥 Pré-requisitos**  
Antes de rodar o projeto, certifique-se de ter instalado:  
- **Flutter** (versão mais recente)  
- **Dart**  
- **Firebase CLI**  
- **Git**  
- **Android Studio ou VS Code**  

### **📌 Configuração do Firebase**  
1️⃣ Acesse [Firebase Console](https://console.firebase.google.com/) e crie um novo projeto.  
2️⃣ Adicione um app **Android** e um **iOS** ao projeto.  
3️⃣ Baixe o arquivo **google-services.json** (Android) e **GoogleService-Info.plist** (iOS).  
4️⃣ Coloque os arquivos dentro do diretório **android/app/** e **ios/Runner/** respectivamente.  
5️⃣ Ative **Firestore, Authentication e Cloud Messaging (FCM)** no Firebase Console.  

### **⚡ Instalando Dependências**  
Execute o seguinte comando para instalar as dependências do projeto:  
```sh
flutter pub get
```

### **🚀 Rodando o Projeto**  
```sh
flutter run
```

Se for rodar com flavors (QA ou Prod):  
```sh
flutter run --flavor qa
flutter run --flavor prod
```

