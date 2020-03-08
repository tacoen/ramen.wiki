# event



---

[[Home]] | [[Syntax Index|index]] | [[Function|func]]### init


*Syntax and default parameters:*

``` python
obj = event(id,label,**kwargs)
```

Create and set an event

``` python
event_test = event( 'test', 'white_room',
    day=2,
    hour=9,
    sun=1,
    require={
        'hygiene': 2
        },
    call='eventest'
    )
```


### is_pass


*Syntax and default parameters:*

``` python
obj.is_pass()
```



### occur


*Syntax and default parameters:*

``` python
obj.occur()
```



### set_occur


*Syntax and default parameters:*

``` python
obj.set_occur(**kwargs)
```



### set_pass


*Syntax and default parameters:*

``` python
obj.set_pass()
```



---

[[Home]] | [[Syntax Index|index]] | [[Function|func]]