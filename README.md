# DublaTrack 🎬

Aplicativo Flutter para pesquisar filmes, séries e animes e destacar conteúdos com áudio/dublagem em Português (PT-BR), além de mostrar onde assistir legalmente.

## Estado atual

Este é um **MVP inicial** preparado para ser colocado no GitHub e aberto no Android Studio/VS Code.

Inclui:
- Tela inicial com conteúdos populares do TMDB.
- Pesquisa.
- Destaque visual "DUBLADO".
- Detalhes do título.
- Provedores de streaming disponíveis pelo TMDB.
- Favoritos / Quero Assistir usando Hive.
- Estrutura separada por `models`, `services`, `screens`, `providers` e `widgets`.
- Configuração da chave TMDB por variável de compilação.
- `.env.example` apenas como referência (não coloque a chave real no GitHub).

## Importante sobre dublagem

O TMDB fornece muitos dados de idioma e metadados, mas o campo `with_original_language` **não significa que existe uma faixa de áudio PT-BR**. Por isso, a camada `DubLanguageService` está isolada para permitir uma fonte específica de disponibilidade/áudio (por exemplo, uma integração licenciada com um provedor de dados) no futuro.

O MVP usa uma heurística inicial baseada em informações de idioma disponíveis e deixa claro no código onde deve ser implementada a verificação definitiva de faixa de áudio.

## 1. Criar a conta/API do TMDB

Crie uma chave de API no TMDB e execute:

```bash
flutter pub get
flutter run --dart-define=TMDB_API_KEY=SUA_CHAVE_AQUI
```

Não publique a sua chave real no GitHub.

## 2. Estrutura

```text
lib/
├── main.dart
├── models/
│   └── media_item.dart
├── providers/
│   ├── favorites_provider.dart
│   └── media_provider.dart
├── screens/
│   ├── home_screen.dart
│   └── details_screen.dart
├── services/
│   ├── tmdb_service.dart
│   ├── dub_language_service.dart
│   └── favorites_service.dart
└── widgets/
    └── media_card.dart
```

## 3. GitHub

Depois de criar o repositório:

```bash
git init
git add .
git commit -m "feat: initial DublaTrack MVP"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/DublaTrack.git
git push -u origin main
```

## Próximos passos

1. Autenticação, se necessário.
2. Melhorar a pesquisa de séries/animes.
3. Integrar uma fonte legal/licenciada para confirmar áudio PT-BR.
4. Melhorar a localização dos provedores por país.
5. Tela "Quero Assistir" e "Já Assisti".
6. Trailer oficial.
7. Avaliação da qualidade da dublagem.
8. Testes automatizados.
