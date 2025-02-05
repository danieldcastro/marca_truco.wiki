### **🔑 Métodos de Autenticação**  
O app permite login por:  
- **Google**  
- **E-mail e senha**  

### **🚀 Fluxo de Login**  
1️⃣ O usuário escolhe um método de login.  
2️⃣ O Firebase Authentication valida a identidade.  
3️⃣ Se for um novo usuário, um documento é criado no Firestore em `/users/{userId}`.  
4️⃣ O token do usuário é salvo no **Hive** para manter a sessão ativa.  

### **🔐 Exemplo de Login com Google**  
```dart
Future<User?> signInWithGoogle() async {
  final GoogleSignInAccount? googleUser = await GoogleSignIn().signIn();
  final GoogleSignInAuthentication? googleAuth = await googleUser?.authentication;
  final credential = GoogleAuthProvider.credential(
    accessToken: googleAuth?.accessToken,
    idToken: googleAuth?.idToken,
  );
  return (await FirebaseAuth.instance.signInWithCredential(credential)).user;
}
```


