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
class ArtifactSet(BaseModel):
    """
    Represents an artifact set.

    Attributes
    ----------
    id: :class:`int`
        The artifact set's ID.
    name: :class:`str`
        The artifact set's name.
    rarity_list: List[:class:`int`]
        Obtainable rarities of the artifact set.
    affix_list: List[:class:`str`]
        The artifact set's set effect list.
    icon: :class:`str`
        The artifact set's icon.
    route: :class:`str`
        The artifact set's route.
    sort_order: :class:`int`
        The artifact set's sort order.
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
