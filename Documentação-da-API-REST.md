Estamos na versão 1 da api e, portanto, a rota para qualquer recurso abaixo segue o padrão `/api/v1/<recurso>`. Exemplo: `/api/v1/pavilions` lista todos os pavilhões.

## Pavilhão
#### GET /pavilions
Lista todos os pavilhões.

#### GET /pavilions/{id}
Apresenta o pavilhão com id denominado na request.

#### POST /pavilions

Cria um novo pavilhão.

```
{
  "name": "PAV VI"
}
```


#### PUT /pavilions
Atualiza um pavilhão com base no id passado no corpo do Json. No exemplo abaixo, atualizamos o nome do pavilhão com 

```
{
  "id": 6,
  "name": "PAV VI"
}
```

#### DELETE /pavilions
Deleta um pavilhão com base no id passado no corpo do Json.

```
{
  "id": 7
}
```

## Sala
#### GET /rooms
Lista todas as salas.

#### GET /rooms/{id}
Apresenta a sala com id denominado na request.

#### POST /rooms
Cria um novo pavilhão.

```
{
  "number": "301",
  "capacity": 30,
  "pavilion": {
    "id": 1
  },
  "roomType": "R"
}
```


#### PUT /rooms
Atualiza uma sala com base no id passado no corpo do Json. No exemplo abaixo, atualizamos a capacidade da sala para 400.

```
{
  "id": 5,
  "number": 301,
  "capacity": 400,
  "pavilion": {
    "id": 1
  },
  "roomType": "R"
}
```

#### DELETE /rooms
Deleta uma sala com base no id passado no corpo do Json.

```
{
  "id": 5
}
```


