## Pavilhão
##### GET /pavilions
Lista todos os pavilhões.

##### GET /pavilions/{id}
Lista o pavilhão com id denominado na request.

##### POST /pavilions

Cria um novo pavilhão.

```
{
  "name": "PAV VI"
}
```


##### PUT /pavilions
Atualiza um pavilhão com base no id passado. No exemplo abaixo, atualizamos o nome do pavilhão com 

```
{
  "id": 6,
  "name": "PAV VI"
}
```
