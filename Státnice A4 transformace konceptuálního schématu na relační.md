# Státnice A4: transformace konceptuálního schématu na relační

Cíl: konceptuální model (ER/UML) → tabulky + IO (PK, UNIQUE, NOT NULL, FK, CHECK).

Značení: # = PK (na papíře podtrhni), \* = NOT NULL, ⊆ = cizí klíč. V SQL: NN = NOT NULL, U = UNIQUE, REF = REFERENCES (u zkoušky tuto legendu napiš).

## 1. Vzorový CREATE TABLE a pravidla

```
CREATE TABLE vuz(
  spz VARCHAR(10),
  vin VARCHAR(17) NN,
  id_zam INT NN,
  CONSTRAINT vuz_pk PRIMARY KEY(spz),
  CONSTRAINT vuz_uk UNIQUE(vin),
  CONSTRAINT vuz_fk FOREIGN KEY(id_zam)
    REFERENCES zamestnanec ON DELETE CASCADE);
```

- U řídí kardinalitu (1:1 × 1:N), NN povinnost. Alternativní klíč = U + NN.
- ON DELETE/UPDATE: NO ACTION, RESTRICT (zakáže), CASCADE (promítne), SET NULL (ne u NN), SET DEFAULT.

## 2. Vztah 1:1

a) Povinný oboustranně: jedna tabulka

```
AB(#id_a, *x, *id_b, *y)        id_b INT NN U
```

b) A nepovinný, B povinný: FK v B

```
A(#id_a), B(#id_b, *id_a), B[id_a] ⊆ A[id_a]
id_a INT NN U REF A
```

c) Oba nepovinné: jako b) bez NN, nebo vztahová tabulka

```
AB(#id_a, *id_b)    id_b U NN, 2x FK
```

Tabulka navíc: žádné NULL, ale víc JOINů.

## 3. Vztah 1:N

```
P(#id_p), C(#id_c, *id_p), C[id_p] ⊆ P[id_p]
id_p INT NN REF P
```

Nepovinné: bez NN, nebo CP(#id\_c, \*id\_p). Povinnost na straně „1“ se ztrácí.

## 4. Vztah M:N

```
AB(#id_a, #id_b, z), AB[id_a] ⊆ A[id_a], AB[id_b] ⊆ B[id_b]
PRIMARY KEY(id_a,id_b), id_a REF A, id_b REF B
```

z = atribut vztahu. Opakování dvojice → dekompozice na entitu: vlastní ID (kratší FK; duplicity hlídá U), nebo slabá s PK(id\_a,id\_b,datum).

## 5. Rekurze

```
osoba(#id, manager_id), osoba[manager_id] ⊆ osoba[id]
manager_id INT REF osoba
```

## 6. ISA (disjoint, complete)

```
1) O(#id, *typ, a, b)
   CHECK((typ='A' AND a IS NOT NULL AND b IS NULL)
      OR (typ='B' AND b IS NOT NULL AND a IS NULL))
2) O(#id), A(#id,*a), B(#id,*b); A[id], B[id] ⊆ O[id]
   id INT PRIMARY KEY REF O
3) A(#id,*spol,*a), B(#id,*spol,*b)
```

- 1: bez JOINů, snadná kontrola; hodně NULL.
- 2: málo NULL, snadné odkazy; JOINy, kontrola triggerem.
- 3: bez JOINu s nadtypem; UNION, chybí společný cíl FK.

## 7. Výlučný vztah (oblouk)

```
platba(#id, id_os, id_fi) + 2x FK
CHECK((id_os IS NULL AND id_fi IS NOT NULL)
   OR (id_os IS NOT NULL AND id_fi IS NULL))
```

FK v různých tabulkách → trigger.

## 8. Ztráta informace a smyčky

- Deklarativně obvykle nezajistíme povinnost na straně „1“ a u M:N, výlučnost a ISA přes více tabulek. Řešení: trigger, aplikace.
- Smyčka = více cest mezi entitami. OK, když mají různý význam (krmí × sponzoruje). Jinak hrozí nekonzistence → další IO.
