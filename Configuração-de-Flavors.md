# Configuração de Flavors

Esta documentação explica como configurar flavors para **QA** e **Produção (Prod)** no aplicativo **Seeis! - Marca Truco**, utilizando dart-define para gerenciamento de ambientes e configurando ícones distintos para cada flavor.

---

## 1️⃣ Criando os Flavors

O Flutter permite definir variáveis dinâmicas para cada ambiente de compilação utilizando dart-define. Para configurar os flavors corretamente, siga os passos abaixo.

### 1.1 Configurando o Arquivo main.dart

Em vez de criar múltiplos arquivos de entrada (main_qa.dart e main_prod.dart), podemos usar um único **main.dart**.

**lib/main.dart**:
```dart
// Captura a variável de ambiente passada via --dart-define
const _flavorEnv = String.fromEnvironment('env');

void main() {
  runApp(App());
}
```

### 1.2 Criando um Gerenciador de Configuração de Ambiente

Crie os seguintes arquivos para definir os valores das variáveis conforme o ambiente:

- lib/core/config/flavors/flavor_enum.dart
- lib/core/config/flavors/flavors.dart

No **flavor_enum.dart**:
```dart
enum FlavorEnum {
  prod,
  qa;

  static FlavorEnum fromString(String? value) => FlavorEnum.values.firstWhere(
        (e) => e.name == value,
        orElse: () => FlavorEnum.prod,
      );

  String get appTitle => switch (this) {
        qa => '[QA] Seeis!',
        prod => 'Seeis!',
      };

  String get baseUrl => switch (this) {
        qa => BaseUrls.qaBaseUrl,
        prod => BaseUrls.prodBaseUrl,
      };
}
```

No **flavors.dart**:
```dart
import 'flavor_enum.dart';

class Flavors {
  Flavors._();

  static FlavorEnum? flavor;

  static void init(String envFlavor) {
    flavor = FlavorEnum.fromString(envFlavor);
  }

  static String get env => flavor?.name ?? '';

  static String get appTitle => flavor?.appTitle ?? '';

  static String get baseUrl => flavor?.baseUrl ?? '';
}
```

E inicie a configuração no **app.dart**:
```dart
void main() {
  // Inicia a classe Flavors com a variável de ambiente
  Flavors.init(_flavorEnv);
  runApp(MyApp());
}
```

---

## 2️⃣ Configuração para Android

Edite o arquivo **android/app/build.gradle** para adicionar os flavors:

```gradle
flavorDimensions "default"

productFlavors {
    qa {
        dimension "default"
        applicationIdSuffix ".qa"
        resValue "string", "app_name", "[QA] Seeis!"
    }
    prod {
        dimension "default"
        resValue "string", "app_name", "Seeis!"
    }
}
```

---

## 3️⃣ Configuração para iOS

Dentro da pasta **iOS**, crie os arquivos:

- **ios/Flutter/qaDebug.xcconfig**
- **ios/Flutter/qaProfile.xcconfig**
- **ios/Flutter/qaRelease.xcconfig**
- **ios/Flutter/prodDebug.xcconfig**
- **ios/Flutter/prodProfile.xcconfig**
- **ios/Flutter/prodRelease.xcconfig**

No **qaDebug.xcconfig**, **qaProfile.xcconfig** e **qaRelease.xcconfig**:
```plaintext
#include "Generated.xcconfig"

FLUTTER_TARGET=lib/main.dart
ASSET_PREFIX=qa
BUNDLE_NAME=[QA] Seeis!
BUNDLE_DISPLAY_NAME=[QA] Seeis!
```

No **prodDebug.xcconfig**, **prodProfile.xcconfig** e **prodRelease.xcconfig**:
```plaintext
#include "Generated.xcconfig"

FLUTTER_TARGET=lib/main.dart
ASSET_PREFIX=prod
BUNDLE_NAME=Seeis!
BUNDLE_DISPLAY_NAME=Seeis!
```

E no **ios/Runner.xcodeproj/project.pbxproj**, mapeie os arquivos .xcconfig para cada configuração.

---

## 4️⃣ Gerando Ícones Diferentes para QA e Produção

Adicione a dependência no **pubspec.yaml**:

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
- android/app/src/qa/res/mipmap-*/ic_launcher.png
- android/app/src/prod/res/mipmap-*/ic_launcher.png
- ios/Runner/Assets.xcassets/AppIcon-qa.appiconset
- ios/Runner/Assets.xcassets/AppIcon-prod.appiconset

Se necessário, substitua os ícones manualmente nesses diretórios.

---

## 5️⃣ Compilando o App com Flavors

Agora, execute os seguintes comandos para testar os flavors:

Para **QA**:
```sh
flutter run --flavor qa --dart-define=env=qa
```

Para **Produção**:
```sh
flutter run --flavor prod --dart-define=env=prod
```

Para compilar APKs:
```sh
flutter build apk --flavor qa --dart-define=env=qa
flutter build apk --flavor prod --dart-define=env=prod
```

Para compilar para iOS:
```sh
flutter build ios --flavor qa --dart-define=env=qa
flutter build ios --flavor prod --dart-define=env=prod
```

Por se tratar de um esboço, a configuração dos flavors poderá sofrer alterações ao decorrer do projeto.

---

## 6️⃣ Configuração do Makefile

O Makefile ajuda a automatizar tarefas de build, limpeza e instalação de dependências. Aqui está a configuração do Makefile:

```makefile
.PHONY: clean get podsRepair build buildBundle buildApk buildIos   
.PHONY: bundleProd bundleQa
.PHONY: apkProd apkQa
.PHONY: iosProd iosQa

clean:
	flutter clean

get:
	flutter pub get

podsRepair:
	$(MAKE) clean
	cd ios && pod deintegrate
	cd ios && rm -rf Podfile.lock
	$(MAKE) get
	cd ios && pod install

build:
	flutter build

buildBundle:
	$(MAKE) build appbundle

buildApk:
	$(MAKE) build apk

buildIos:
	$(MAKE) build ios

bundleProd:
	$(MAKE) buildBundle --release --flavor prod

bundleQa:
	$(MAKE) buildBundle --release --flavor qa

apkProd:
	$(MAKE) buildApk --release --flavor prod

apkQa:
	$(MAKE) buildApk --release --flavor qa

iosProd:
	$(MAKE) buildIos --release --flavor prod

iosQa:
	$(MAKE) buildIos --release --flavor qa
```

---

## 7️⃣ Configuração do launch.json

O arquivo `launch.json` permite definir configurações específicas para iniciar o aplicativo em diferentes modos (QA, Produção, release). Adicione o seguinte `launch.json` à sua pasta `.vscode`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Seeis! - QA",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "toolArgs": [
                "--flavor",
                "qa",
                "--dart-define",
                "env=qa"
            ]
        },
        {
            "name": "Seeis! - PROD",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "toolArgs": [
                "--flavor",
                "prod",
                "--dart-define",
                "env=prod"
            ]
        },
        {
            "name": "Seeis! - QA (release mode)",
            "request": "launch",
            "type": "dart",
            "flutterMode": "release",
            "program": "lib/main.dart",
            "toolArgs": [
                "--flavor",
                "qa",
                "--dart-define",
                "env=qa"
            ]
        },
        {
            "name": "Seeis! - PROD (release mode)",
            "request": "launch",
            "type": "dart",
            "flutterMode": "release",
            "program": "lib/main.dart",
            "toolArgs": [
                "--flavor",
                "prod",
                "--dart-define",
                "env=prod"
            ]
        }
    ]
}
```