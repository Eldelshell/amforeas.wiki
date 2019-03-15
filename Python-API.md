# A simple API for Python to work with a Jongo Backend.

Python classes have this property called ```__dict__``` which makes handling prototypes almost as easy as with `JavaScript`. In the _extras/python_ folder of jongo, you'll find two Python scripts.

If you want to easily communicate with a jongo server, you can use the *jongo.py* API to let it handle much of the communication with the server. In the *jongo-test.py* file you'll find an usage example like this:

```python
import jongo

class Car(jongo.JongoModel):
    def __init__(self, id=None, model=None, maker=None, fuel=None, transmission=None, year=None):
        jongo.JongoModel.__init__(self)
        self.id = id
        self.idCol = "cid"
        self.model = model
        self.maker = maker
        self.fuel = fuel
        self.transmission = transmission
        self.year = year

class CarStore(jongo.JongoStore):
    def __init__(self):
        jongo.JongoStore.__init__(self)
        self.model = Car
        self.proxy = jongo.Proxy("localhost:8080","demo1","car", Car)

if __name__ == '__main__':
    carstore = CarStore()
    carstore.load()
    for car in carstore.data:
        print car

    c1 = Car(None, "206cc", "Peugeot", "Gasoline", "Manual", 2008)
    carstore.add(c1)
    carstore.sync()

    c1 = carstore.get_at(carstore.count() - 1)
    c1.set('model', "206")
    c1.set('maker', "PPegoushn")
    carstore.update(c1)
    carstore.sync()

    # We need to refresh the object since it has changed after the sync
    c1 = carstore.get_at(carstore.count() - 1)
    carstore.remove(c1)
    carstore.sync()
```

First `import jongo` which imports the needed classes for you to work with: 
  * `Proxy`: Proxies are used by Stores to handle the loading and saving of Model data.
  * `JongoModel`: Represents some object that your application manages.
  * `JongoStore`: The Store class encapsulates a client side cache of Model objects. Stores load data via a Proxy
  * `Page`: Used by proxies to hold paging data.
  * `Sort`: Used by proxies to hold sorting data.

Then create two classes, one which describes our Car object and extends from `JongoModel` and the `CarStore` which extends from `JongoStore`. 

```python
class Car(jongo.JongoModel):
    def __init__(self, id=None, model=None, maker=None, fuel=None, transmission=None, year=None):
        jongo.JongoModel.__init__(self)
        self.id = id
        self.idCol = "cid"
        self.model = model
        self.maker = maker
        self.fuel = fuel
        self.transmission = transmission
        self.year = year
```

In this case, the Car table doesn't use a standard *id* column, but one named *cid* and this has to be described in our implementation by setting the property `self.idCol = "cid"`. Also, you don't need to map every column of the _car_ table, but take into account that `NOT NULL` columns will fail.

Defining the store is easier since we only need to provide the previously defined model and a Proxy:

```python
class CarStore(jongo.JongoStore):
    def __init__(self):
        jongo.JongoStore.__init__(self)
        self.model = Car
        self.proxy = jongo.Proxy("localhost:8080","demo1","car", Car)
```

When creating the CarStore, we need to provide a Proxy with the configuration to our Jongo server, the resource we want to access and finally, the Car model.

With everything set up, we can start working with jongo. First, create the store and load the data:

```python
carstore = CarStore()
carstore.load()
```

Each store contains all the returned objects in the *data* list which can be looped:
```python
for car in carstore.data:
    print car
```

It's important to call the `sync()` method after modifying the Store so that the data is synchronized with the database if the store property `autoSync` is `False`:

```python
c1 = Car(None, "206cc", "Peugeot", "Gasoline", "Manual", 2008)
carstore.add(c1)
carstore.sync()
```

==Model Persistence==
Instead of using a store, which has to load a list of data, you can directly work with a model and its proxy:

```python
class Car(jongo.JongoModel):
    def __init__(self, id=None, model=None, maker=None, fuel=None, transmission=None, year=None):
        jongo.JongoModel.__init__(self)
        self.id = id
        self.idCol = "cid"
        self.model = model
        self.maker = maker
        self.fuel = fuel
        self.transmission = transmission
        self.year = year
        self.proxy =  jongo.Proxy("localhost:8080","demo1","car", Car)
```

In this case, we only need to define our model with its Proxy, next we can work with it directly:

```python
car = Car()
car.ghost = True # we have to indicate that this instance is new
car.model = "foo"
...
car.commit()
```

This way we created and persisted a new Car, we can now work with an already existing one (given that we know its id):

```python
car = Car(1)
car.load() # here get the data from jongo
car.set('model', 'foo')
car.commit()
# now delete it
car.destroy()
```

# Paging
Paging is defined by the `Page` object which takes two properties: limit and offset. This object is used by `Proxy` to send request to Jongo. By default, every `Proxy` starts with a page of size 25 but you can change this, i.e to 50:

```python
class MakerData(jongo.JongoModel):
    def __init__(self, id=None, maker=None, year=None, month=None, sales=None):
        jongo.JongoModel.__init__(self)
        self.id = id
        self.maker = maker
        self.year = year
        self.month = month
        self.sales = sales

class MakerDataStore(jongo.JongoStore):
    def __init__(self):
        jongo.JongoStore.__init__(self)
        self.model = MakerData
        # define our Proxy with a page size of 50
        self.proxy = jongo.Proxy("localhost:8080","demo1","maker_stats", MakerData, 50)
```

Every Store provides three methods for paging: page(), next_page() and prev_page(). This methods will access and modify the Page object in the Proxy to return the corresponding data. Here's an example from `jongo-test.py`:

```python
mds = MakerDataStore()
mds.load()
assert mds.count() == 50
d1 = mds.get_at(0)
assert d1.id == 0
assert mds.page() == 0

mds.page(5)
mds.load()

d1 = mds.get_at(0)
assert mds.count() == 50
assert d1.id == 250
assert mds.page() == 5

mds.next_page()
mds.load()
d1 = mds.get_at(0)
assert mds.count() == 50
assert d1.id == 300
assert mds.page() == 6

mds.prev_page()
mds.prev_page()
mds.load()
d1 = mds.get_at(0)
assert mds.count() == 50
assert d1.id == 200
assert mds.page() == 4
```

# Sorting and Filtering
Sorting is defined by a `Sort`object which is used by a `Proxy` to obtain data from Jongo in the order you defined. Every store provides two methods for sorting: sort and unsort.

```python
    carstore.sort('model','DESC')
    carstore.load()
    carstore.unsort()
    carstore.load()
```

The `load()` calls are necessary if the `autoLoad` property is `False`. Sorting happens on the Jongo side. On the other hand, filtering happens on the current data from the `Store`:

```python
    cars = carstore.filter(lambda x: x.model == 'C2')
    assert len(cars) == 1
    cars = carstore.filter(lambda x: x.year > 2007 and x.year <= 2010)
    assert len(cars) == 2
```

The `filter` simply calls [http://docs.python.org/library/functions.html#filter filter] on the data list held by the store, so it works pretty much the same.

# API

##JongoModel
Represents some object that your application manages.

### Properties
  * id: The id of the object. Default: None
  * idCol: if present, the values in this column will be mapped to `id`. Default: None
  * ghost: True when a object exists but hasn't been persisted.
  * dirty: True if this object has been modified but hasn't been persisted.
  * dead: True if the object has been removed but hasn't been persisted.
  * proxy: The proxy used by this model to communicate with Jongo.
### Methods
  * set(attr, value): Use the set method to change values of an instance. You can also use `instance.attr = value`, but remember to set `instance.dirty = True`.
  * load(): loads the values for this instance.
  * commit(): persist the changes in the model.
  * destroy(): deletes the current instance from the database.

## JongoStore
The Store class encapsulates a client side cache of Model objects. Stores load data via a Proxy
### Properties
  * proxy: The proxy used by this store to communicate with Jongo.
  * model: The model used by this Store to map the data.
  * autoLoad: Call the load method when the store is instantiated and when a paging or sorting action is taken. Default is False. Affects the following methods:
    * Constructor
    * page, next_page, prev_page
    * sort, unsort
  * autoSync: Calls the sync method on each call to the store. Default is False. Affects the following methods:
    * add
    * remove
    * update
  * data: An array of models.
  * pageSize: The number of records retrieved on paging. Default is 25

### Methods
  * add(obj): Adds a new instance to the store.
  * remove(obj): Removes the instance from the store.
  * update(obj): Replaces the existing instance with the given one.
  * get_at(index): Returns the instance in the given index of the array.
  * get_by_id(id) Searches the data array for an object with the given id and returns it.
  * count(): Current length of the data array.
  * filter(lambda): Returns a list with the objects which apply to the filter.
  * load(): Load the values from Jongo for the current *page*.
  * sync(): Synchronizes all the models in the store which have changed (dirty, ghost, dead)
  * page(): Returns the current page we're on
  * page(index): Go to that page index.  Returns index.
  * next_page()
  * prev_page()
  * sort(column, direction): Creates a new Sort object and resets the Proxy to use it.
  * unsort(): Removes any sort object from the Proxy. 
 
## Proxy
Proxies are used by Stores and Models to handle the loading and saving of data.
### Properties
  * url: The URL where Jongo is listening.
  * path: The path to our resource.
  * model: The model to use for the mapping.
  * page: The page the proxy is currently in.
  * sort: Sorting object used by the proxy.