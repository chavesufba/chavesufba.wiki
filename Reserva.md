### GET /bookings
Lista todas as reservas.

### GET /bookings/{id}
Apresenta a reserva com o id passado como parâmetro.

### POST /bookings
Cria uma nova reserva.

```
POST /bookings
{
  "teacher": {
    "id": 1
  },
  "room": {
    "id": 2
  },
  "startTime": "2016-09-15T08:50:00-0300",
  "endTime": "2016-09-15T10:40:00-0300",
  "technician": {
    "id": 1
  },
  "status": "P"
}
```

### PUT /bookings/{id}
Atualiza uma reserva com base no id passado como parâmetro. No exemplo abaixo, atualizamos o status de uma reserva.

```
PUT /bookings/4
{
  "teacher": {
    "id": 1
  },
  "room": {
    "id": 2
  },
  "startTime": "2016-09-15T08:50:00-0300",
  "endTime": "2016-09-15T10:40:00-0300",
  "technician": {
    "id": 1
  },
  "status": "A"
}
```

### DELETE /bookings/{id}
Deleta uma reserva com base no id passado como parâmetro.

```
DELETE /bookings/3
```