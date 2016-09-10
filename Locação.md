### GET /leasings
Lista todas as locações.

### GET /leasings/{id}
Apresenta a locação com o id passado como parâmetro.

### POST /leasings
Cria uma nova locação.

```
POST /leasings
{
  "room": {
    "id": 2
  },
  "startTime": "2016-09-12T18:30:00-0300",
  "endTime": "2016-09-12T20:30:00-0300",
  "person": {
    "id": 3
  }
}
```

### PUT /leasings/{id}
Atualiza uma locação com base no id passado como parâmetro. No exemplo abaixo, atualizamos a hora de início e a hora de término da locação.

```
PUT /leasings/2
{
  "room": {
    "id": 2
  },
  "startTime": "2016-09-15T08:50:00-0300",
  "endTime": "2016-09-15T10:40:00-0300",
  "person": {
    "id": 3
  }
}
```

### DELETE /leasings/{id}
Deleta uma locação com base no id passado como parâmetro.

```
DELETE /leasings/3
```