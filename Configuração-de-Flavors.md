# Configuração de Flavors no Flutter

Esta documentação explica como configurar flavors para **QA** e **Produção (Prod)** no aplicativo **marca_truco**, utilizando `dart-define` para gerenciamento de ambientes e configurando ícones distintos para cada flavor.

---

## 1️⃣ Criando os Flavors

O Flutter permite definir variáveis dinâmicas para cada ambiente de compilação utilizando `dart-define`. Para configurar os flavors corretamente, siga os passos abaixo.

### 1.1 Configurando o Arquivo `main.dart`

Em vez de criar múltiplos arquivos de entrada (`main_qa.dart` e `main_prod.dart`), podemos usar um único **`main.dart`**.

**`lib/main.dart`**:
```dart
import 'package:flutter/material.dart';
import 'app.dart';

void main() {
  // Captura a variável de ambiente passada via --dart-define
  const environment = String.fromEnvironment('ENV', defaultValue: 'qa');
  runApp(MyApp(environment: environment));
}
```

### 1.2 Criando um Gerenciador de Configuração de Ambiente

Crie um arquivo `lib/flavors.dart` para definir os valores das variáveis conforme o ambiente:

```dart
class Flavors {
  final String apiUrl;
  final String environment;

  static Flavors? _instance;

  factory Flavors({required String apiUrl, required String environment}) {
    _instance ??= Flavors._internal(apiUrl, environment);
    return _instance!;
  }

  Flavors._internal(this.apiUrl, this.environment);

  static Flavors get instance => _instance!;

  static void init() {
    const env = String.fromEnvironment('ENV', defaultValue: 'qa');

    if (env == 'qa') {
      Flavors(apiUrl: "https://api-qa.marca_truco.com", environment: env);
    } else {
      Flavors(apiUrl: "https://api-prod.marca_truco.com", environment: env);
    }
  }
}
```

E inicie a configuração no `app.dart`:
```dart
void main() {
  Flavors.init();
  runApp(MyApp());
}
```

---

## 2️⃣ Configuração para Android

Edite o arquivo **`android/app/build.gradle`** para adicionar os flavors:

```gradle
flavorDimensions "default"

productFlavors {
    qa {
        dimension "default"
        applicationIdSuffix ".qa"
        resValue "string", "app_name", "Marca Truco QA"
    }
    prod {
        dimension "default"
        resValue "string", "app_name", "Marca Truco"
    }
}
```

---

## 3️⃣ Configuração para iOS

Dentro da pasta **iOS**, crie os arquivos:

- **`ios/Flutter/qa.xcconfig`**
- **`ios/Flutter/prod.xcconfig`**

No **qa.xcconfig**:
```plaintext
#include "Generated.xcconfig"
ENV=qa
```

No **prod.xcconfig**:
```plaintext
#include "Generated.xcconfig"
ENV=prod
```

E no **ios/Runner.xcodeproj/project.pbxproj**, mapeie os arquivos `.xcconfig` para cada configuração.

---

## 4️⃣ Gerando Ícones Diferentes para QA e Produção

Adicione a dependência no `pubspec.yaml`:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.13.1
flutter_icons:
  android: true
  ios: true
  adaptive_icon_background: "#ffffff"
  adaptive_icon_foreground: "assets/icon_foreground.png"
  image_path: "assets/icon_prod.png"
  remove_alpha_ios: true

  flavors:
    qa:
      image_path: "assets/icon_qa.png"
    prod:
      image_path: "assets/icon_prod.png"
```

Agora, gere os ícones:

Para QA:
```sh
flutter pub run flutter_launcher_icons:main -f pubspec.yaml --flavor qa
```

Para Produção:
```sh
flutter pub run flutter_launcher_icons:main -f pubspec.yaml --flavor prod
```

Os ícones serão gerados em:
- `android/app/src/qa/res/mipmap-*/ic_launcher.png`
- `android/app/src/prod/res/mipmap-*/ic_launcher.png`
- `ios/Runner/Assets.xcassets/AppIcon-qa.appiconset`
- `ios/Runner/Assets.xcassets/AppIcon-prod.appiconset`

Se necessário, substitua os ícones manualmente nesses diretórios.

---

## 5️⃣ Compilando o App com Flavors

Agora, execute os seguintes comandos para testar os flavors:

Para **QA**:
```sh
flutter run --flavor qa --dart-define=ENV=qa
```

Para **Produção**:
```sh
flutter run --flavor prod --dart-define=ENV=prod
```

Para compilar APKs:
```sh
flutter build apk --flavor qa --dart-define=ENV=qa
flutter build apk --flavor prod --dart-define=ENV=prod
```

Para compilar para iOS:
```sh
flutter build ios --flavor qa --dart-define=ENV=qa
flutter build ios --flavor prod --dart-define=ENV=prod
```

Por se tratar de um esboço, a configuração dos flavors poderá sofrer alterações ao decorrer do projeto.
