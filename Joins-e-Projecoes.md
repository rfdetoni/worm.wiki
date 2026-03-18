# Joins e Projecoes

Use `@DbJoin` para descrever relacionamentos e `@DbColumn(expr = ...)` para trazer campos projetados.

## Exemplo

```java
@DbJoin(table = "authors", alias = "author", on = "author.id = book.author_id")
AuthorRef author,

@DbColumn(expr = "author.name", value = "authorName")
String authorName
```

## Boas praticas

- Use alias explicito no join.
- Qualifique colunas no `on` para evitar ambiguidade.
- Nao use `void`/`Void` em campos anotados com `@DbJoin`.
- Para joins simples, prefira um `record` enxuto como tipo do join.

Voltar para [Home](Home).

