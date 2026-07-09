# Minha Dieta - Firebase com Login Google

Essa versão sincroniza notebook e celular usando Firebase.

## Passo a passo simples

1. Acesse o Firebase e crie um projeto.
2. Vá em Authentication > Sign-in method.
3. Ative Google.
4. Vá em Firestore Database e crie o banco em modo produção.
5. Vá em Project settings > General > Your apps.
6. Crie um app Web e copie o `firebaseConfig`.
7. Abra o arquivo `index.html` e substitua:

const firebaseConfig = {
  apiKey: "COLE_AQUI",
  authDomain: "COLE_AQUI.firebaseapp.com",
  projectId: "COLE_AQUI",
  storageBucket: "COLE_AQUI.appspot.com",
  messagingSenderId: "COLE_AQUI",
  appId: "COLE_AQUI"
};

pelos dados do seu Firebase.

## Regras do Firestore

Em Firestore > Rules, coloque:

rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /dietas/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}

## Como usar

- No notebook: abra o app > Resumo > Entrar com Google > Salvar na nuvem.
- No celular: abra o app > Resumo > Entrar com Google > Puxar dados da nuvem.

Depois disso, ao salvar alterações, ele tenta sincronizar automaticamente.
