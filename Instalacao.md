# Instalacao

## Dependencia Maven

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

## Credenciais para GitHub Packages

Configure seu `~/.m2/settings.xml`:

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

## Checklist rapido

- Java 25+
- Maven 3.9+ (ou `./mvnw`)
- Token GitHub com permissao de leitura de packages

Voltar para [Home](Home).

