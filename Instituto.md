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
