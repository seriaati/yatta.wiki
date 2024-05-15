## Starting and Closing the Client Properly
**Remember** to call `start` and `close` or use the `async with` syntax!
```py
import yatta

async with yatta.YattaAPI() as api:
    ...

# Or
api = yatta.YattaAPI()
await api.start()
...
await api.close()
```

## Finding Model's Attributes
If you're using an IDE like pycharm or VSCode, you can `alt + left click` on a variable and it will lead you the source code of the wrapper, from there you can see the model's docstring.
```py
class BookSeries(BaseModel):
    """Represents a series of books.

    Attributes:
        id (int): The ID of the series.
        name (str): The name of the series.
        story (str): The story of the series.
        image_list (list[str]): A list of image URLs.
    """
```

## Catching exceptions

All exception classes can be found in [ambr/exceptions.py](https://github.com/seriaati/yatta/blob/main/yatta/exceptions.py), Catch them with `try-except`.
```py
import yatta

async with yatta.YattaAPI() as api:
    try:
        await api.fetch_character(0)
    except yatta.exceptions.DataNotFoundError:
        print("Character does not exist.")
```
