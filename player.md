# player
Base: [[ramen_object]]

Create player object  

Say, our character has cash 200, and musical ability:

``` python
    mc = player(
        score=0,
        level=0,
        cash=200,
        pref=0,
        bank=999
    )
    mc.ability = ['music']
```


### banking

*Syntax and default parameters:*

``` python
obj.banking(ammount=0,where=bank,to=cash)
```


### gain

*Syntax and default parameters:*

``` python
obj.gain(what,value=1)
```


### load

*Syntax and default parameters:*

``` python
obj.load(id=None,**kwargs)
```


### newname

*Syntax and default parameters:*

``` python
obj.newname(name,lastname)
```


### pay

*Syntax and default parameters:*

``` python
obj.pay(where,ammount)
```


### set_limit

*Syntax and default parameters:*

``` python
obj.set_limit(key,value=None)
```

see: ramu.limit()

---

