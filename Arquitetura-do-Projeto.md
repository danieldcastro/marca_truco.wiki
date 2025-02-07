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

/lib
├── main.dart
├── core                // Configurações globais e serviços essenciais do app
│   ├── firebase        // Inicialização do Firebase (Auth, Firestore, FCM, etc.)
│   ├── di             // Injeção de dependências (com get_it ou Modular)
│   ├── theme          // Configuração do tema (light, dark, etc.)
│   ├── config         // Definições globais do app (ex: ambientes QA/Prod)
│   └── localization   // Internacionalização e arquivos de tradução
└── modules             // Módulos específicos do app
    ├── auth           // Autenticação (login, cadastro e estado)
    ├── score          // Lógica e interface da pontuação
    ├── team           // Gerenciamento de equipes
    └── notifications  // Serviço e estado das notificações (FCM)

```

Por se tratar de um esboço, a arquitetura poderá sofrer alterações ao decorrer do projeto.

