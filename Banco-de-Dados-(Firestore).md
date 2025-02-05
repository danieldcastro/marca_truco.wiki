### **📂 Estrutura do Firestore**  
O Firestore será estruturado com as seguintes collections:  

```
/users/{userId}  # Armazena informações dos usuários
/teams/{teamId}  # Armazena os times
/games/{gameId}  # Armazena as partidas
```

### **🔐 Regras de Segurança**  
As regras de segurança do Firestore garantirão que apenas usuários autorizados possam acessar os dados:  

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /teams/{teamId} {
      allow read, write: if request.auth != null;
    }
    match /games/{gameId} {
      allow read, write: if request.auth != null;
    }
  }
}
```