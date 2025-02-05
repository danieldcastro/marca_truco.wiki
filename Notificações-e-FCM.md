### **🔔 Configuração do Firebase Cloud Messaging (FCM)**  
1️⃣ Ative o FCM no **Firebase Console**.  
2️⃣ No app, adicione a dependência:  
```sh
flutter pub add firebase_messaging
```
3️⃣ No Android, edite o `AndroidManifest.xml` para permitir notificações.  

### **📩 Envio de Notificações**  
O app enviará notificações para:  
✅ Informar sobre ranking e desempenho das equipes.  
✅ Avisar quando uma nova partida for iniciada.  
✅ Enviar mensagens engraçadas para incentivar os jogadores.  

### **🔹 Exemplo de Recebimento de Notificações no Flutter**  
```dart
FirebaseMessaging.onMessage.listen((RemoteMessage message) {
  print("Nova notificação: ${message.notification?.title}");
});
```



