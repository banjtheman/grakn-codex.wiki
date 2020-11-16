# Raq Graql queries

You can also run raw graql quires if you know what to input.

## Read

These are queries that will read data


```python
query = `match $Company isa Company; get;`
answers = codexkg.raw_graql(query, "read")
print(answers)
```


## Write

These are queries that will write data

```python
query = 'insert $x isa emotion; $x "like"'
answers = codexkg.raw_graql(query, "write")
print(answers)
```
