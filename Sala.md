## Sala
#### GET /rooms
Lista todas as salas.

#### GET /rooms/{id}
Apresenta a sala com id passado como parâmetro.

#### POST /rooms
Cria um novo pavilhão.

```
POST /rooms
{
  "number": "301",
  "capacity": 30,
  "pavilion": {
    "id": 1
  },
  "roomType": "R"
}
```


#### PUT /rooms/{id}
Atualiza uma sala com base no id passado passado como parâmetro. No exemplo abaixo, atualizamos a capacidade da sala para 400.

```
PUT /rooms/5
{
  "number": 301,
  "capacity": 400,
  "pavilion": {
    "id": 1
  },
  "roomType": "R"
}
```

#### DELETE /rooms/{id}
Deleta uma sala com base no id passado como parâmetro.

```
DELETE /rooms/5
```
