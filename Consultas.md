# Consultas

## Finder

```java
List<User> all = User.find.all();
Optional<User> byId = User.find.byId(id);
```

## ActiveRecord

```java
List<Appointment> all = Appointment.all();
Optional<Appointment> one = Appointment.byId(id);
long total = Appointment.count();
```

## Filtros com FilterBuilder

```java
FilterBuilder filter = new FilterBuilder()
    .eq("status", "ACTIVE")
    .order("created_at", "DESC");

Slice<User> page = User.find.all(filter, Pageable.of(0, 20));
```

## Observacoes

- Prefira filtros reutilizaveis para consultas recorrentes.
- Para debug, habilite logs SQL em `DEBUG`.

Voltar para [Home](Home).

