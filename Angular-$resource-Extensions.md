# Angular $resource Extension (_resource)

## About
The resource extensions (`_resource`) service wraps angular's `$resource` service to provide the following utilities:

* **Nested Resources**: Allows a developer to nest $resources, providing an easy method to manage and manipulate children endpoints. Child endpoints automatically connect to their parent and the developer doesn't have to track which resource a child may be under.

* **Methods**: Developers can create methods for $resources that allow for validation, data manipulation, etc, to be built into the $resource declaration rather than elsewhere. Methods can be made available on instantiated $resources or statically. 

* **Get With Children**: After creating a _resource and declaring its possible children, a developer may query any variety of ways to get the main object and a combination (or all) of its children at once. It works like $resource so you may use the $resource in the view without having to wait for the promise to return.

While $resource is amazing in itself, we wanted to provide a more declarative approach to $resource management. Typically if you wanted more functions out of your resources, you'd have to create a service that instantiated a resource and then managed the resource with methods on that service. This extension creates one stop call for both your $resource and its management.

Here's how your usage may look like:

```javascript
//will explain the '^' later on, but the arguments are otherwise almost exactly the same as $resource
var People = _resource('people/:id/', {id:'@id', department:'^department_id'})
    .method('sayHello', function(){
      console.log(this.name + ' says Hello!');
    });

var Department = _resource('departments/:id/', {'id':'@department_id'})
    .child('employees', People) //create 'employees' nested resource using People
    .method('hire', function(person){ //create a method for hiring people onto a department
      this.people.push(person);
      return this.$save();
    })
    .static('getManagers', function(){   //static methods only work on non-instanced Department _resource
      return this.get({'jobTitle':'manager'});
    });
```
Now that you've declared departments and people, you can use them like so:

```javascript
//by default, getWithChildren will get all the children
var Sales = Department.getWithChildren({'name':'Sales'}); 
//the above request will look like: GET /departments?name=Sales
//a subsequent request will go out: GET /people?deparment_id=1
//and then the promise will resolve :)
Sales.$promise.then(example);

function function example(){
  //by default we prefix children results with a '_' but it's configurable/removable
  Sales._people.hire(new Person({'name': 'Joey', 'jobTitle':'manager'}));
  Sales._people[0].sayHello(); //will output 'Joey says Hello!'
}
```
You don't have to use .getWithChildren at all, all children are just added as an array to the _resource as well:
```javascript
//Say we want to get all the women who work in accounting
var Accounting = Department.get({'name':'Accounting'});
var Accounting.$promise.then(example);

function function example(){
  var Accountants = Accounting.$children['People'];
  //since the people $resource is nested, no need to specify department on the query :)
  var FemaleAccountants = Accountants.query({'sex': 'female'});
  //the above request will look like: GET /people?department_id=2&sex=female
}
```

### Configuration
The ResourceGenerator provider takes in 4 arguments:
- `url`: the URL to get this resource from.
- `paramDefaults`: the hash of parameter defaults for this resource, exactly like $resource. Will also take a function that returns an object.
- `children`: child endpoints. Configured like so:
```javascript
  {
    //A name for your child endpoint.
    'name': 'owners', 
    //URL for this endpoint.
    'url': 'carowners/{id}', 
    //Exactly like the parent, will take an object or a function that returns an object.
    'params': {'id':'@id'}, 
    //Object that has as a key a query field on this child and as a value a variable name to fetch from its parent.
    'link': {'car_id', 'id'} 
  }
```

## Usage
To simply create a standard $resource just call ResourceGenerator with only the first 2 parameters:
```javascript
//creates a Cars resource and binds the "id" query field to the object's id
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'});
```
As you can expect, a $resource is returned pointing to the cars endpoint and matches the id url query field with the object's id.

Children endpoints are automatically added to the instance of the parent's resource. Like so:
```javascript
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'}, [
  {
    'name': 'owners',
    'url': 'owners/:id/',
    'params': {'id':'@id'},
    'link': {'car_id', 'id'}
  }
]);

//now when we get an instance of Car we also get some helper variables:
var prius = Cars.get({'id':1});
var priusOwners;

//we wait for the car to be fetched
prius.$promise.then(function(){
  //$owners automatically get added to prius with their "car_id" query param set to the prius' id.
  priusOwners = prius.$owners.query();
});
```

### Methods
Methods allow the manipulation of resource instantiated with your resource-generator. Example:
```javascript
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'}).method('paint', function(color){
  this.color = color;
  return this.$save();
}

//then anywhere you want to use the Cars
var prius = new Cars();
prius.paint('blue');
```

### Statics
Statics (static methods) however, work in the non-instantiated ResourceGenerator, like so:
```javascript
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'}).static('getAllRedCars', function(){
  return this.query({color:'red'});
}

//now to get that list of red cars you call
var redCars = Cars.getAllRedCars();
```

### Extends
Extends are simply _both_ a method and a static - as in they work on both instantiated and non-instantiated versions of your resource object.
```javascript
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'}).extend('toggleIgnition', function(car){
  var useCar = (this.id) ? this : car;
  //toggle between on/off
  useCar.on = !useCar.on;
  
  return useCar.$save();
}

//now we can use that method with an instantiated Car
var prius = new Cars({'name':'prius'});
//turn car on
prius.toggleIgnition();
//and turn it back off, using the non-instantiated Cars
Cars.toggleIgnition(prius);
```

### Other Helper Stuff

#### Function Params
You can use a function in place of default params that returns the params. This function is $injected but only when called, so it's safe to set up during the config phase of your app. Like so:
```javascript
//modifying the default params in this case, but this works for any time you pass in a parameters list
//In this example, I want to attach a user's login role to all calls made from my resources.
ResourceGeneratorProvider.defaults.params = function(RolesService){
  if(RolesService.myRole){
    return {'user_role': RolesService.myRole};
  }
}
```

#### GetWithChildren()
GetWithChildren() is a default method for all ResourceGenerators. It will parallel load all of the resource's childrens and save their result to the resource. Like so:
```javascript
var Cars = ResourceGenerator('cars/:id/', {'id':'@id'}, [
  {
    'name': 'owners',
    'url': 'owners/:id/',
    'params': {'id':'@id'},
    'link': {'car_id', 'id'}
  }
]);

var prius = Cars.getWithChildren({'id':5});
var priusOwners;

prius.$promise.then(function(){
  priusOwners = prius._owners;
});
```