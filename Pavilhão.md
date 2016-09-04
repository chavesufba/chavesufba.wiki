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
