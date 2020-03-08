# ramen_object



---

[[Home]] | [[Syntax Index|index]] | [[Function|func]]### init


*Syntax and default parameters:*

``` python
obj = ramen_object(id=None,**param)
```



### files


*Syntax and default parameters:*

``` python
obj.files(key=None,scope=None)
```

set object as files container


### get_dir


*Syntax and default parameters:*

``` python
obj.get_dir(p=0)
```



### index


*Syntax and default parameters:*

``` python
obj.index(what,where=None,ext=rpy)
```



### index_update


*Syntax and default parameters:*

``` python
obj.index_update(what=apps,**kwargs)
```



### load


*Syntax and default parameters:*

``` python
obj.load(id=None,**kwargs)
```

chain for child-class


### makegallery


*Syntax and default parameters:*

``` python
obj.makegallery(what,where)
```



### makestyle


*Syntax and default parameters:*

``` python
obj.makestyle(key,val)
```



### makestyle_area


*Syntax and default parameters:*

``` python
obj.makestyle_area(key,val)
```



### makestyle_hbar


*Syntax and default parameters:*

``` python
obj.makestyle_hbar(key,val)
```



### setdata


*Syntax and default parameters:*

``` python
obj.setdata(key,**kwargs)
```

set object as data container


### setdefault


*Syntax and default parameters:*

``` python
obj.setdefault(key,default,param=True)
```



### ui_set


*Syntax and default parameters:*

``` python
obj.ui_set(noparam=False,**kwargs)
```

Set the 'ramen_object' as `uiobj`. it can be retrieved by `obj.ui`. `uiobj` was base on `rn_obj`.
See: [[uiobj example|game-hud]]


---

[[Home]] | [[Syntax Index|index]] | [[Function|func]]