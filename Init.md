# Codex Init

In order to use Codex, we need to have Grakn and Redis running. The provided docker-compose file is set up to store data in local folders.

```
mkdir -p data
mkdir -p redis_data
docker-compose up -d
```

However, if you have your own grakn or redis hosted and have passwords, You can pass in the parameters for Codex to use.


```python
uri = localhost:48555
credentials = "Grakn Password"
redis_host = localhost
redis_port = 6379
redis_db = 0
redis_password = "Redis Password"

codexkg = CodexKg(
    uri=uri,
    credentials=credentials,
    redis_host=redis_host,
    redis_port=redis_port,
    redis_db=redis_db,
    redis_password=redis_password,
)
```

### Importing Schema to Codex

If you already have a Grakn database and want to be able to use Codex on it, you can import your schema for Codex to use and begin using it right away

```python
from codex import CodexKg

# Init Codex 
codexkg = CodexKg()

# Connect to keyspace that already exists
codexkg.create_db(MY_KEYSPACE, check_grakn=True)

#Find all of my concept
ans = codexkg.find(MY_CONCEPT)

print(ans)
```
