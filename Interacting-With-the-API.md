# How-To
To interact with the Project Yatta API, use the `YattaAPI` class.

```py
import yatta

async with yatta.YattaAPI() as api:
    await api.fetch_characters()
```

You can find all methods that the client has in [yatta/client.py](https://github.com/seriaati/yatta/blob/main/yatta/client.py)