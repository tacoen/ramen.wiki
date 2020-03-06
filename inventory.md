# inventory

str(object='') -> string

Return a nice string representation of the object.
If the argument is a string, the return value is the same object.

Base: [[ramen_object]]
### init

``` python
obj = inventory(store,max=24)
```

### [add](#inventory-add)

``` python
obj.add(item)
```

### [drop](#inventory-drop)

``` python
obj.drop(item_id)
```

### [transfer](#inventory-transfer)

``` python
obj.transfer(item_id,store=storage)
```

### [use](#inventory-use)

``` python
obj.use(item_id,who=None)
```

[[Home]] | [[index]]