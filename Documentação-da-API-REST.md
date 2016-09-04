Estamos na versão 1 da api e, portanto, a rota para qualquer recurso abaixo segue o padrão `/api/v1/<recurso>`. Exemplo: `/api/v1/pavilions` lista todos os pavilhões.

## Pavilhão
#### GET /pavilions
Lista todos os pavilhões.

#### GET /pavilions/{id}
Lista o pavilhão com id denominado na request.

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

