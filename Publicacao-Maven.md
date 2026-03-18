# Publicacao Maven

WORM pode ser publicado no GitHub Packages com Maven Deploy.

## Repositorio de destino

`https://maven.pkg.github.com/rfdetoni/worm`

## Fluxo recomendado

```bash
# atualizar versao no pom.xml
# exemplo: 1.0.2 -> 1.0.3

git add pom.xml
git commit -m "release: 1.0.3"
git tag -a v1.0.3 -m "Release 1.0.3"
git push origin master v1.0.3
```

## Observacao importante

GitHub Packages nao permite sobrescrever a mesma versao. Se houver `409 Conflict`, publique uma nova versao.

## Mais detalhes

- [`PUBLISHING.md`](PUBLISHING.md)
- [`PUBLICATION_CHECKLIST.md`](PUBLICATION_CHECKLIST.md)

Voltar para [Home](Home).

