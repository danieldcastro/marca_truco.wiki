### **📦 Estrutura do Projeto**  
O app segue a estrutura **Modular + Bloc + Result**, garantindo uma arquitetura escalável e organizada.  

📌 **Principais Tecnologias:**  
- **Modular**: Para injeção de dependências.  
- **Bloc**: Para gerenciamento de estado.  
- **Hive**: Para armazenamento local.  
- **Firestore**: Para persistência de dados em tempo real.  
- **FCM**: Para notificações push.  

📌 **Estrutura de Diretórios:**  
```
/flutter_project
  ├── apps/
  │   ├── main_app/                # Aplicativo principal (shell)
  │   ├── auth_app/                # Módulo de autenticação
  │   ├── notifications_app/        # Módulo de notificações
  │   ├── storage_app/              # Módulo de armazenamento
  │   ├── user_profile_app/         # Módulo de perfil de usuário
  │   ├── match_app/                # Módulo de partida
  │
  ├── packages/
  │   ├── auth_service/             # Serviço de autenticação (Firebase)
  │   ├── notifications_service/    # Serviço de notificações (FCM)
  │   ├── storage_service/          # Serviço de armazenamento (Firestore/Hive)
  │   ├── user_service/             # Serviço de usuários
  │   ├── match_service/            # Serviço de partida
  │
  ├── shared (Adicionar conforme necessário)/      # Componentes compartilhados
  │   ├── widgets/                                 # Widgets reutilizáveis
  │   ├── enums/                                   # Enums compartilhados
  │   ├── mixins/                                  # Mixins compartilhados
  │
  ├── pubspec.yaml                                 # Configuração principal

```

