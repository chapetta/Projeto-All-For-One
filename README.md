# All For One · SQL com Northwind

Em quais ordens de compra o fornecedor é 3 e o status é 2? Quantos pedidos passaram por uma transportadora específica? Este repositório reúne 27 exercícios de MySQL da minha formação na Trybe, com uma base de comércio e logística.

## Consultas para explorar

| Pergunta | Exemplo |
|---|---|
| Como listar os nomes e códigos de produtos em ordem alfabética? | [Ordenação de produtos](desafio6.sql) |
| Como encontrar um intervalo de datas? | [Período de envio da ordem](desafio16.sql) |
| Como filtrar fornecedor e status ao mesmo tempo? | [Ordens de compra](desafio18.sql) |

## Uma conferência de contagem

Ao filtrar pedidos dos funcionários 5 e 6 enviados pela transportadora 2, a regra de transporte deve valer para os dois funcionários. Na [resposta original do exercício 19](desafio19.sql), o `AND` se aplica apenas ao segundo funcionário. A consulta abaixo agrupa a condição em `IN` e evita incluir pedidos do primeiro por engano.

```sql
SELECT COUNT(*) AS orders_count
FROM northwind.orders
WHERE employee_id IN (5, 6)
  AND shipper_id = 2;
```

Na base de exemplo, as duas consultas retornam 2 pedidos. A diferença aparece se o funcionário 5 registrar uma entrega pela transportadora 3. A condição com IN mantém essa entrega fora da contagem. Os arquivos dos exercícios foram preservados para comparação.

## Como reproduzir

Use uma instância local de estudo do MySQL. Revise [a base de exemplo da Trybe](northwind.sql) antes de importá-la. Os exercícios de 1 a 19 são consultas. Os de 20 a 27 alteram ou excluem registros e devem ser executados apenas em uma cópia descartável.

[Meu perfil de Dados e BI](https://github.com/chapetta) · [Projeto de mobilidade](https://github.com/chapetta/rentabilidade-uber-99)

<details>
<summary>Enunciados dos 27 exercícios da Trybe</summary>

<p> 
  1.  Exiba apenas os nomes dos produtos na tabela products

   <br><br>
2.  Exiba os dados de todas as colunas da tabela products<br><br>
3.  Escreva uma query que exiba os valores da coluna que representa a primary key da tabela products<br><br>
4.  Conte quantos registros existem na coluna product_name da tabela products
<br><br>
5. Monte uma query que exiba os dados da tabela products a partir do quarto registro até o décimo terceiro.<br><br>
6.  Exiba os dados das colunas product_name e id da tabela products de maneira que os resultados estejam em ordem alfabética dos nomes.<br><br>
7. Mostre apenas os ids dos 5 últimos registros da tabela products (a ordenação deve ser baseada na coluna id).
<br><br>
8. Faça uma consulta que retorne três colunas, respectivamente, com os nomes 'A', 'Trybe' e 'eh', e com valores referentes a soma de '5 + 6', a string 'de', a soma de '2 + 8'.<br><br>
9. Mostre todos os valores de notes da tabela purchase_orders que não são nulos.
<br><br>
10. Mostre todos os dados da tabela purchase_orders em ordem decrescente, ordenados por created_by em que o created_by é maior ou igual a 3.

Ordene também os resultados pelo id de forma crescente, como critério de desempate para a ordenação.<br><br>
11. Exiba os dados da coluna notes da tabela purchase_orders em que seu valor de Purchase generated based on Order é maior ou igual a 30 e menor ou igual a 39.

✨ Dica: Purchase generated based on Order é um valor atribuído à coluna notes e não uma coluna.<br><br>
12.  Mostre as submitted_date de purchase_orders em que a submitted_date é do dia 26 de abril de 2006.<br><br>
13. Mostre o supplier_id das purchase_orders em que o supplier_id seja 1 ou 3.<br><br>
14. Mostre os resultados da coluna supplier_id da tabela purchase_orders em que o supplier_id seja maior ou igual a 1 e menor ou igual 3.<br><br>
15. Mostre somente as horas (sem os minutos e os segundos) da coluna submitted_date de todos registros da tabela purchase_orders.

No resultado, a hora extraída da coluna submitted_date deve ser chamada de submitted_hour<br><br>
16. Exiba a submitted_date das purchase_orders que estão entre 2006-01-26 00:00:00 e 2006-03-31 23:59:59.<br><br>
17. Mostre os registros das colunas id e supplier_id das purchase_orders em que os supplier_id sejam tanto 1, ou 3, ou 5, ou 7.<br><br>
18.  Mostre todos os registros de purchase_orders que tem o supplier_id igual a 3 e status_id igual a 2.<br><br>
19. Mostre a quantidade de pedidos que foram feitos na tabela orders pelo employee_id igual a 5 ou 6, e que foram enviados através do método(coluna) shipper_id igual a 2.

No resultado, a coluna que contém a contagem de pedidos deve ser chamada de orders_count.<br><br>
20. Adicione à tabela order_details um registro com order_id: 69, product_id: 80, quantity: 15.0000, unit_price: 15.0000, discount: 0, status_id: 2, date_allocated: NULL, purchase_order_id: NULL e inventory_id: 129.<br><br>
21. Adicione com um único INSERT, duas linhas à tabela order_details com os mesmos dados do requisito 20.<br><br>
22. Atualize todos os dados de discount do order_details para 15.<br><br>
23. Atualize os dados da coluna discount da tabela order_details para 30, onde o valor na coluna unit_price seja menor que 10.0000.<br><br>
24. Atualize os dados da coluna discount da tabela order_details para 45, onde o valor na coluna unit_price seja maior que 10.0000 e o id seja um número entre 30 e 40.<br><br>
25. Delete todos os dados em que a unit_price da tabela order_details seja menor que 10.0000.<br><br>
26. Delete todos os dados em que a unit_price da tabela order_details seja maior que 10.0000.<br><br>
27. Delete todos os dados da tabela order_details<br><br>
</p>

</details>
