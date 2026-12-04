# Shop (Flutter)

Catálogo de produtos de uma loja, em Flutter. Projeto de estudos de 2023, focado em **gerenciamento de estado com Provider**.

## Funcionalidades

- **Grade de produtos** com imagem e nome (dados de exemplo, em `data/dummy_data.dart`).
- **Favoritar** um produto tocando no coração.
- **Filtro** no menu da barra superior: "Somente Favoritos" ou todos.
- **Tela de detalhe** do produto, aberta por rota nomeada.

## Como o estado funciona

- `Product` e `ProductList` usam `ChangeNotifier`.
- A lista é entregue ao app com `ChangeNotifierProvider`, e cada item da grade recebe o seu produto pelo Provider.
- Por isso, favoritar um produto atualiza só aquele item, e o filtro atualiza a grade.

## Organização (`lib/`)

- `models/`: `Product` e `ProductList` (estado).
- `pages/`: visão geral dos produtos e detalhe.
- `components/`: grade e item de produto.
- `Ultils/app_routes.dart`: nomes das rotas.

O botão do carrinho aparece no item, mas ainda não tem ação.

## Como rodar

```bash
flutter pub get
flutter run
```

Feito com Flutter 3 e Dart 2.17 a 2.19. O `pubspec.yaml` pede Dart abaixo de 3.0; num Flutter mais novo, é preciso ajustar o `environment` antes do `pub get`.
