# Marcador de Truco - Flutter + Firebase

Bem-vindo à documentação do **Marcador de Truco**! Este projeto foi criado para facilitar a marcação de pontos em partidas de Truco Mineiro e Paulista, além de permitir a gestão de equipes e rankings em tempo real.

## **✨ Recursos Principais**  

✅ **Marcação de Pontos:** Suporte para Truco Mineiro e Paulista, com gestos intuitivos para pontuação (toque para 1 ponto, arrastar para cima para 3 pontos).  
✅ **Gerenciamento de Equipes:** Cada usuário pode fazer parte de várias equipes, e qualquer membro pode iniciar partidas.  
✅ **Times Dinâmicos:** Os times são formados na hora do jogo, mas sempre com os mesmos membros da equipe.  
✅ **Ranking Inteligente:** Classificação baseada em vitórias e derrotas, separada por modalidade e número de jogadores.  
✅ **Modos de Jogo:**  
   - **Modo Ranqueado:** Partidas valendo pontos no ranking.  
   - **Modo Livre:** Melhor de 3, sem impacto no ranking.  
   - **Variante para 3 jogadores** (somente no Modo Livre).  
✅ **Sorteador de Equipes Automático:**  
   - **Pra que bater reis?** Use o sorteador automático de equipes estilo **Chwazi** para definir quem joga junto sem discussão!  
✅ **Notificações Personalizadas:**  
   - Envio de mensagens engraçadas sobre o ranking para incentivar o jogo.  
   - Opção para os usuários escolherem se querem receber notificações.  
✅ **Sincronização em Tempo Real:** Partidas e rankings atualizados automaticamente usando Firestore Snapshots.  

## **🛠️ Tecnologias e Ferramentas**  

- **Arquitetura:** Microsserviços.  
- **Banco de Dados:** Firebase Firestore.  
- **Autenticação:** Firebase Authentication (Google e e-mail/senha).  
- **Notificações:** Firebase Cloud Messaging (FCM).  
- **Gerenciamento de Estado:** Bloc.  
- **Armazenamento Local:** Hive.  
- **Injeção de Dependências:** Modular + Result.  
- **Testes:** integration_test.  
- **Análise de Código:** dart code metrics + dart analysis.  
- **Build e Deploy:**  
  - **Flavors** para diferentes ambientes de build.  
  - **Codemagic** para CI/CD.  
  - **Shorebird** para atualizações over-the-air.  

## 📂 Documentação
- [[Guia de Instalação]]
- [[Arquitetura do Projeto]]
- [[Banco de Dados (Firestore)]]
- [[Autenticação e Permissões]]
- [[Notificações e FCM]]
- [[Testes e CI/CD]]
