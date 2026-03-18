# WORM Wiki

Guia rapido para uso do WORM no GitHub.

## Indice

- [Visao Geral](#visao-geral)
- [Instalacao](#instalacao)
- [Primeiros Passos](#primeiros-passos)
- [Mapeamento de Entidades](#mapeamento-de-entidades)
- [Consultas com Finder e ActiveRecord](#consultas-com-finder-e-activerecord)
- [Filtros e Paginacao](#filtros-e-paginacao)
- [Joins e Projecoes](#joins-e-projecoes)
- [Auditoria, Soft Delete e Versao](#auditoria-soft-delete-e-versao)
- [Repositorio com SQL Nativo](#repositorio-com-sql-nativo)
- [Logs SQL](#logs-sql)
- [Publicacao e Consumo via Maven](#publicacao-e-consumo-via-maven)
- [Links Uteis](#links-uteis)

## Visao Geral

O **WORM** (Weightless ORM) e um ORM leve para Java/Spring Boot, focado em:

- mapeamento simples com anotacoes
- SQL legivel e auditavel
- suporte a filtros, joins, projecoes e paginacao
- uso sem JPA/Hibernate

## Instalacao

Adicione no `pom.xml` do projeto consumidor:

```xml
<repositories>
  <repository>
    <id>github</id>
    <name>GitHub Packages</name>
    <url>https://maven.pkg.github.com/rfdetoni/worm</url>
  </repository>
</repositories>

<dependency>
  <groupId>br.com.liviacare</groupId>
  <artifactId>worm</artifactId>
  <version>1.0.2</version>
</dependency>
```

E configure credenciais no Maven (`~/.m2/settings.xml`):

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>SEU_USUARIO_GITHUB</username>
      <password>SEU_TOKEN_GITHUB</password>
    </server>
  </servers>
</settings>
```

ou utilize o repositório jitpack.io
```xml
<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>

<dependency>
	    <groupId>com.github.rfdetoni</groupId>
	    <artifactId>worm</artifactId>
	    <version>Tag</version>
	</dependency>
```

## Primeiros Passos

1. Anote a entidade com `@DbTable`, `@DbId` e `@DbColumn`.
2. Escolha o estilo de acesso:
   - `Finder<T, ID>`
   - `ActiveRecord<T, ID>`
3. Execute consultas com `FilterBuilder` e `Pageable`.

## Mapeamento de Entidades

Exemplo basico com `Finder`:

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
```

## Consultas com Finder e ActiveRecord

### Finder

```java
List<User> all = User.find.all();
Optional<User> one = User.find.byId(userId);
```

### ActiveRecord

```java
List<Appointment> all = Appointment.all();
Optional<Appointment> one = Appointment.byId(id);
long total = Appointment.count();
```

> Veja mais em `ACTIVERECORD.md`.

## Filtros e Paginacao

```java
FilterBuilder filter = new FilterBuilder()
    .eq("status", "ACTIVE")
    .order("created_at", "DESC");

Slice<User> page = User.find.all(filter, Pageable.of(0, 20));
```

Recursos comuns:

- `eq`, `ne`, `in`, `like`
- ordenacao com `order`
- pagina com `Pageable`/`Slice`/`Page`

## Joins e Projecoes

Use `@DbJoin` para relacionamentos e `@DbColumn(expr = ...)` para colunas projetadas:

```java
@DbJoin(table = "authors", alias = "author", on = "author.id = book.author_id")
AuthorRef author,

@DbColumn(expr = "author.name", value = "authorName")
String authorName
```

Boas praticas:

- sempre usar alias explicito
- evitar `Void`/`void` em campos com `@DbJoin`
- preferir `record` de join enxuto quando nao precisar da entidade completa

## Auditoria, Soft Delete e Versao

Anotacoes disponiveis:

- auditoria: `@CreatedAt`, `@UpdatedAt`, `@CreatedBy`, `@UpdatedBy`
- soft delete: `@DeletedAt`, `@Active`
- lock otimista: `@DbVersion`

## Repositorio com SQL Nativo

O WORM suporta interfaces anotadas com `@QueryRepository` e metodos `@Query`.

Use quando voce quer SQL explicito, mantendo integracao com o ecossistema do framework.

## Logs SQL

Para logar SQL interpolado em DEBUG, habilite os loggers:

```yaml
logging:
  level:
    br.com.liviacare.worm.orm.OrmManager: DEBUG
    app.orm.sql: DEBUG
```

## Publicacao e Consumo via Maven

- Publicacao: GitHub Packages (`https://maven.pkg.github.com/rfdetoni/worm`)
- Workflow CI/CD: `.github/workflows/publish.yml`
- Guia de publicacao: `PUBLISHING.md`

## Links Uteis

- `README.md`
- `ACTIVERECORD.md`
- `PACKAGE_ORGANIZATION.md`
- `PUBLISHING.md`
- Issues: https://github.com/rfdetoni/worm/issues

---

Se quiser, no proximo passo eu ja separo esta wiki em multiplas paginas (ex.: `wiki-installation.md`, `wiki-querying.md`, `wiki-joins.md`) para ficar no formato ideal da Wiki do GitHub.
