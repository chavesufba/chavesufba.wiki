Estamos na versão 1 da api e, portanto, a rota para qualquer recurso abaixo segue o padrão `/api/v1/<recurso>`. Exemplo: `/api/v1/pavilions` lista todos os pavilhões.

Quer testar as rotas? Use o [Postman](https://www.getpostman.com/)!


## Instituto
#### GET /institutes
Lista todos os institutos.

#### GET /institutes/{id}
Apresenta o pavilhão com id denominado na request.

#### POST /institutes
Cria um novo instituto.

```
POST /institutes
{
  "name": "Instituto de Matemática"
}
```

#### PUT /institutes/{id}
Atualiza um instituto com base no id passado como parâmetro. No exemplo abaixo, atualizamos o nome do instituto que possui id 2

```
PUT /institutes/2
{
  "id": 6,
  "name": "PAV VI"
}
```

#### DELETE /pavilions/{id}
Deleta um pavilhão com base no id passado como parâmetro.

```
DELETE /pavilions/2
```


## Pavilhão
#### GET /pavilions
Lista todos os pavilhões.

#### GET /pavilions/{id}
Apresenta o pavilhão com id denominado na request.

#### POST /pavilions

Cria um novo pavilhão.

```
POST /pavilions
{
  "name": "PAV VI"
}
```

#### PUT /pavilions/{id}
Atualiza um pavilhão com base no id passado como parâmetro. No exemplo abaixo, atualizamos o nome do pavilhão que possui id 6.

```
PUT /pavilions/6
{
  "id": 6,
  "name": "PAV VI"
}
```

#### DELETE /pavilions/{id}
Deleta um pavilhão com base no id passado como parâmetro.

```
DELETE /pavilions/2
```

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


