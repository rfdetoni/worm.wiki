# WORM Wiki Home

WORM (Weightless ORM) e um ORM leve para Java com Spring Boot, focado em SQL explicito, mapeamento simples por anotacoes e boa ergonomia para consultas.

## Comece por aqui

- [Instalacao](Instalacao)
- [Consultas](Consultas)
- [Joins e Projecoes](Joins-e-Projecoes)
- [Publicacao Maven](Publicacao-Maven)

## O que o WORM oferece

- Mapeamento de entidades com `@DbTable`, `@DbId`, `@DbColumn`
- Consultas com `Finder` e `ActiveRecord`
- Filtros fluentes com `FilterBuilder`
- Paginacao com `Pageable`, `Slice` e `Page`
- Joins com `@DbJoin` e projecoes por expressao SQL
- Soft delete, auditoria e lock otimista

## Exemplo rapido

```java
@DbTable("users")
public record User(
    @DbId UUID id,
    @DbColumn("name") String name,
    @DbColumn("email") String email
) implements Finder<User, UUID> {

    @Override
    public Class<User> entityClass() {
        return User.class;
    }

    public static final Finder<User, UUID> find = () -> User.class;
}

List<User> users = User.find.all();
```

## Referencias do repositorio

- [`README.md`](README.md)