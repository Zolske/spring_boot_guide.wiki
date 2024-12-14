# Hibernate JPA CRUD

## What is Hibernate?
A framework for persisting (*saving*) Java objects in a database.
- Hibernate handles all the low-level SQL.
- Minimizes the amount of JDBC code you have to develop.
- Hibernate provides the Object-to-Relational Mapping (ORM).

## Object-To-Relational Mapping (ORM)
The developer defines mapping between Java classes and database table.
![orm](https://github.com/Zolske/spring_boot_guide/blob/main/images/orm.webp)

### What is JPA?
- **J**ava **P**ersistence **A**PI (JPA).
- Standard API for Object-to-Relational-Mapping (ORM).
- Only a specification.
- Defines a set of interfaces.
- Requires an implementation to be usable.
- The Hibernate vendor is one of the most popular JPA implementations.
- Vendors can be switched because the JPA specifications (*interface*) are the same.