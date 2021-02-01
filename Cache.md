# Cache

Codex utilizes Redis to cache metadata and query results, it's turn on by default, but you can disable it if you have a more lean use case. 

```python
def main():
    print("Codex Example")

    # Init Codex
    codexkg = CodexKg(use_redis=False)

    # Connect to keyspace
    codexkg.create_db("tech_example")
```

Data is stored in memory and can be used however you see fit.