# Simple Select

## List All
```
List<People> lista = new Select(em)
	.from(People.class)
	.getResultList();
```

## List by id
```
People p = new Select(em)
	.from(People.class)
	.where()
		.equal(People_.id, 1)
	.end()
	.getSingleResult()
```