# Query MongoDB

## Trova tutte le risorse con il dato isActive corrispondente a true

Risultati: 51

```
{isActive: true}
```

---

## Trova tutte le risorse con il dato age maggiore di 26

Risultati: 54

```
{age: {$gt: 26}}
```

---

## Trova tutte le risorse con il dato age maggiore di 26 e minore o uguale a 30

Risultati: 19

```
{age: {$gt: 26, $lte: 30}}
```

---

## Trova tutte le risorse con il dato eyes che sia brown o blue

Risultati: 66

```
{eyeColor: {$in: ['brown', ‘blue']}}
```

---

## Trova tutte le risorse che non presentano il dato eyes uguale a green

Risultati: 66

```
{eyeColor: {$not: {$eq: ‘green'}}}
```

---

## Trova tutte le risorse che non presentano il dato eyes uguale a green e neanche blue

Risultati: 35

```
{eyeColor: {$not: {$in: ['green', ‘blue']}}}
```

---

## Trova tutte le risorse con il dato company uguale a "FITCORE" e ritorna solo l'email

Risultati: 1

```
{{company: ‘FITCORE’},{email: true, _id: false}}
```
