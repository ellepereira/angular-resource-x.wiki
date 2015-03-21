# $resource extension (_resource)

## About
The resource extensions (`_resource`) service wraps angular's `$resource` service to provide the following utilities:

* **Nested Resources**: Allows a developer to nest $resources, providing an easy method to manage and manipulate children endpoints. Child endpoints automatically connect to their parent and the developer doesn't have to track which resource a child may be under.

* **Methods**: Developers can create methods for $resources that allow for validation, data manipulation, etc, to be built into the `$resource` declaration rather than elsewhere. Methods can be made available on instantiated $resources or statically. 

* **Get With Children**: After creating a `_resource` and declaring its possible children, a developer may query any variety of ways to get the main object and a combination (or all) of its children at once. It works like `$resource` so you may use the `$resource` in the view without having to wait for the promise to return.

While $resource is amazing in itself, we wanted to centralized resource/data management. Typically if you wanted more functionality out of your resources, you'd have to create a service that instantiated a resource and then managed the resource with methods on that service. This extension creates one stop call for both your $resource and its management.

## Usage
```javascript
//will explain the '^' later on, but the arguments are otherwise almost exactly the same as $resource
var Workers = _resource('people/:id/', {id:'@id', department:'^department_id'})
    .method('sayHello', function(){
      console.log(this.name + ' says Hello!');
    });

var Department = _resource('departments/:id/', {'id':'@department_id'})
    .child('employees', Workers) //create 'employees' nested resource using Workers
    .method('hire', function(person){ //create a method for hiring workers onto a department
      this._employees.push(person); //by default, children get prefixed with _
      return this.$save();
    })
    .static('getManagers', function(){   //static methods only work on non-instanced Department _resource
      return this.get({'jobTitle':'manager'});
    });
```
Now that you've declared Departments and Workers (nested as employees), you can use them like so:

```javascript
//by default, getWithChildren will get all children
var Sales = Department.getWithChildren({'name':'Sales'}); 
//the above sends out 2 requests: GET /departments?name=Sales and GET /people?department_id=1
Sales.$promise.then(example);

function function example(){
  //by default we prefix children results with a '_' but it's configurable/removable
  Sales._people.hire(new Person({'name': 'Joey', 'jobTitle':'manager'}));
  Sales._people[0].sayHello(); //will output 'Joey says Hello!'
}
```

You don't have to use .getWithChildren at all, all children are just added as an array to the _resource as well:
```javascript
//Say we want to get all the female workers who work in accounting
var Accounting = Department.get({'name':'Accounting'});
var Accounting.$promise.then(example);

function function example(){
  var Accountants = Accounting.$children['employees'];
  var FemaleAccountants = Accountants.query({'sex': 'female'});
  //the above request will look like: GET /people?department_id=2&sex=female
  //the department_id is inferred from the parent
}
```

### Creating a _resource
`_resource` takes the same arguments to create a resource as `$resource`. Any resource you can create with $resource can be created with _resource.

#### Nesting Resources
The `^` as the first character in a param map stands in place of a `@` letting `_resource` know to look for this parameter on its `$parent` property. You can go all sorts of crazy with '^' as they DO work through multiple levels (`^^^id` would get the ID of an object 3 levels above this one). Alternatively you can simply use the $parent variable like you would in a plain $resource call:
```javascript
var People = _resource('people/:id/', {id:'@id', department:'@$parent.department_id'})
```
Either way, the People resource will look for a parent containing the department_id value and pass it on to all its calls. This way when its created through a parent department, all subsequent calls to People will attempt to filter by department_id.

#### Using Nested Resources
You can then nest the declared resource using the `child(name, function)` method. The method can also take in all children at once if you pass in an object, like so:
```javascript
//declare both employees and computers nested _resources
var Department = _resource('departments/:id/', {'id':'@department_id'})
    .child({
      'employees': _resource('people/:id/', {'id':'@id', 'department':'^department_id'}),
      'computers': _resource('computers/:id/', {'id':'@comp_id', 'department':'^department_id'})
    });
```
Once nested, resources can be accessed through the `$children` property on the parent or may automatically be loaded using the `getWithChildren(params, children)` method.
```javascript
//... skipping the promises part for these examples
var IT = Department.get({'name':'IT'});
var computers = IT.$children['computers'].query();
console.log(computers); //outputs the computers belonging to this department
//OR
var IT = Department.getWithChildren({'name':'IT'}, ['computers']);
console.log(IT._computers); //outputs the computers belonging to this department
```

#### Adding Methods
There are 3 different kinds of methods you can attach to a _resource:
* method - Methods only attach to instantiated _resources (so the _resource once you get it back from the database or create using new).
* static - Statics (short for static methods) only attach to the _resource and not its instances (so Department, but not IT).
* extend - is really just both a method and a static. The developer will need to be aware of the context on their own.

There's many ways to add methods, as shown:
```javascript
//using func(name, method) syntax:
var Department = _resource('departments/:id/', {'id':'@department_id'})
  // hires a person to work at a department. "this" is the specific instance of a department
  .method('hire', function(person){
    this._employees.push(person);
    return this.$save();
  })
  // gets all departments whose income is above 9001
  .static('getProfitable', function(){
    return this.query({'income':9001});
  })
  // if a department is passed in, gets the income of that department,
  // otherwise gets income of all departments
  .extend('getIncome', function(department){
    if(department){
      return department.income; //in the real world, wrap this in a $q.when...
    }
    else{
      return this.query().$promise.then(function(allDepartments){
        return allDepartments.reduce(function(profits, department){
          return profits + department.income;
        }, 0);
      });
    }
  })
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