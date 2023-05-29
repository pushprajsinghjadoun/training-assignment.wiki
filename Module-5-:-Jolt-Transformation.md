# What is Jolt Transformation

Jolt Transformation is a Java-based open-source library that provides a simple and flexible way to transform JSON data. It allows you to define a set of transformation rules in JSON format that can be applied to your input JSON data to produce the desired output.

JSON to JSON transformation library written in Java where the "specification" for the transform is itself a JSON document.

Jolt supports various transformations, such as shifting, renaming, deleting, modifying, and adding fields to JSON data.

Jolt Transformation is widely used in data integration and ETL (Extract, Transform, Load) workflows to transform JSON data from one format to another. It can be easily integrated into any Java-based application or used as a standalone tool.

Jolt supports multiple output formats, such as JSON, CSV, and TSV.

Overall, Jolt Transformation is a powerful and flexible tool for working with JSON data, and it can help you to quickly and easily transform your JSON data in a variety of ways.

## Useful for 

1.Transforming JSON data from ElasticSearch, MongoDb, Cassandra, etc before sending it off to the world.

2.Extracting data from a large JSON documents for your own consumption.


## JOLT basic Structure

```
[ 
  { 
    "operation": "", 
    "spec": { 
        
    } 
  } 
] 
```

Where:
* "operations": type of transformation that will be applied.
* "spec": area where to put the transformation.
* "[]": the JOLT self base structure is also a JSON, with that there is an array that allows chaining diverse operations.


# JOLT operations

Shift, default,remove,sort,cardinality, modify-default-beta and modify-overwrite-beta are JOLT operations.

## shift 
Changes the structure of a JSON, keeping the values contained in that same JSON file.

Example of Shift operations are:

We have an input JSON containing information about Clients:
```
{ 
  "client": { 
    "name": "Sample Client", 
    "email": "sample-client@email.com", 
    "ssn": "123.456.789.10", 
    "birthDate": "02/15/1985", 
    "address": "Sample Client street, 123",
    "country": "United States",
    "number": "8888-8888"
  } 
}
```
And we want a new JSON with the following structure:

```
{
  "customer" : {
    "fullName" : "Sample Client",
    "birthDate" : "02/15/1985",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "United States"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}
```
Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "birthDate": "customer.birthDate",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```



Screenshot

![Screenshot 2023-05-16 125930](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/1bcb6ff2-f61b-4f38-9f46-84c526741577)


## Default

Used to add new fields or objects in a JSON, if they do not already exist.

Its use consists in navigating the JSON structure to the desired level and inserting the field or object with its respective value. In case of the field declared in the transformation already exists in the input JSON, the transformation will have no effect.


Let's see the example below:

```
{
  "costumer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```

We need a JSON that in addition to the name and ssn, also contains the customer's date of birth.

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```

Our transformation will be:

```
[  
  {
    "operation": "default",
    "spec": {
      "customer": {
        "birthDate": "01/01/1970"
      }
    }
]
```
Screenshot :

![Screenshot 2023-05-16 133742](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/0fa00daa-d2fa-474a-9e77-76dfc78b2fb3)


## remove

Used to remove fields or objects from a JSON.Its use consists in navigating the input JSON structure to the desired level and informing the field to be removed.

Let's see the example below:

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```
However, we need a JSON that only contains the customer's name and ssn:

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
````
Our transformation will be:

```
[
  {
    "operation": "remove",
    "spec": {
      "customer": {
        "birthDate": ""
      }
    }
  }
]
```


Screenshot:


![Screenshot 2023-05-16 134212](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/05dff35d-8d2a-47d1-9dae-c7233ae7ee15)


## Short

Used to sort fields and object in a JSON in alphabetical order.The ordering of fields and objects cannot be configured, therefore all JSON will be affected. Only the fields and objects names are ordered and not their values.

Let's see the example below:

```
{
  "employee": {
    "phone": "9 9999-9999",
    "name": "Employee Sort",
    "birthDate": "01/01/1980",
    "role": "JOLT Analyst"
  }
}
```
We need all fields contained in the input JSON to be ordered in alphabetical order:

```
{
  "employee": {
    "birthDate": "01/01/1980",
    "name": "Employee Sort",
    "phone": "9 9999-9999",
    "role": "JOLT Analyst"
  }
}
```

For the operation sort, we don't need to define the "spec" object that we always use together with the "operation" field.
Our transformation will be:

```
[
  {
    "operation": "sort"
  }
]
```


Screenshot:

![Screenshot 2023-05-16 134631](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/ba811443-a83a-4829-bd12-d61dfd63489f)


## cardinality

Used to transform simple fields and objects into lists objects and vice-versa.when we transform a list object to a simples field or object, only the first element of the list will be considered.

Let's see the example below:

```
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```

We need to transform the "products" object into a list:

```
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}
```

Our transformation will be:

```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```

Screenshot: 
![Screenshot 2023-05-16 135017](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/cc29d72a-9c8b-4ffa-a001-cb95665ebf0b)


* In case we have a list of products:


```
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    },
    {
      "name": "Product B",
      "id": "456-B",
      "value": 20
    }
  ]
}
```

And we need to transform that list into a simple object:

```
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}

```

Our transformation will be:

```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "ONE"
    }
  }
]
```
Screenshot:

![Screenshot 2023-05-16 135449](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/2ea1c9ef-e422-4b9b-a1e5-706ae41c550c)

## modify-default-beta & modify-overwrite-beta

Write calculated values to elements in the target JSON. Calculations include basic string and math operations (toLower, toUpper, concat, min/max/abs, toInteger, toDouble, toLong and can be applied to source JSON values.

input JSON:

```
{
  "STRING": {
    "product": "Product A",
    "company": "company a",
    "value": "100",
    "measureWithSpaces": "  10 meters "
  },
  "NUMBER": {
    "array": [ 3, 5, 2, 7, 1 ],
    "negativeValue": -100,
    "positiveValue": 50
  },
  "TYPE": {
    "value": 10.5,
    "stringBoolean": "true",
    "objectWithNull": {
      "fielWithValue": "ABC",
      "nullField": null
    }
  },
  "LIST": {
    "array": [ "c", "t", "m", "a" ],
    "stringField": "123"
  }
}
```

Transformations:

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "STRING": {
        "product": "=toLower(@(1,product))",
        "company": "=toUpper(@(1,company))",
        "product_company": "=concat(@(1,product),'_',@(1,company))",
        "joinProductCompany": "=join(' - ',@(1,product),@(1,company))",
        "splitProductCompany": "=split('[-]',@(1,joinProductCompany))",
        "substringProduct": "=substring(@(1,product),0,4)",
        "value": "=leftPad(@(1,value),6,'A')",
        "measure": "=trim(@(1,measureWithSpaces))"
      },
      "NUMBER": {
        "minArray": "=min(@(1,array))",
        "maxArray": "=max(@(1,array))",
        "absoluteValue": "=abs(@(1,negativeValue))",
        "averageArray": "=avg(@(1,array))",
        "sumArray": "=intSum(@(1,array))",
        "subtrArray": "=intSubtract(@(1,positiveValue), 20)",
        "division": "=divide(@(1,positiveValue),2)",
        "divisionRound": "=divideAndRound(3,@(1,positiveValue),3)"
      },
      "TYPE": {
        "integerValue": "=toInteger(@(1,value))",
        "booleano": "=toBoolean(@(1,stringBoolean))",
        "stringValue": "=toString(@(1,value))",
        "stringBoolean": "=size",
        "objectWithNull": "=recursivelySquashNulls"
      },
      "LIST": {
        "arrayFirstItem": "=firstElement(@(1,array))",
        "arrayLastItem": "=lastElement(@(1,array))",
        "arrayElement": "=elementAt(@(1,array),2)",
        "fieldToList": "=toList(@(1,stringField))",
        "orderedArray": "=sort(@(1,array))"
      }
    }
  }
]
```
Output JSON

```
{
  "STRING": {
    "product": "product a",
    "company": "COMPANY A",
    "value": "AAA100",
    "measureWithSpaces": "  10 meters ",
    "product_company": "product a_COMPANY A",
    "joinProductCompany": "product a - COMPANY A",
    "splitProductCompany": [
      "product a ",
      " COMPANY A"
    ],
    "substringProduct": "prod",
    "measure": "10 meters"
  },
  "NUMBER": {
    "array": [ 3, 5, 2, 7, 1 ],
    "negativeValue": -100,
    "positiveValue": 50,
    "minArray": 1,
    "maxArray": 7,
    "absoluteValue": 100,
    "averageArray": 3.6,
    "sumArray": 18,
    "subtrArray": 30,
    "division": 25,
    "divisionRound": 16.667
  },
  "TYPE": {
    "value": 10.5,
    "stringBoolean": 4,
    "objectWithNull": {
      "fielWithValue": "ABC"
    },
    "integerValue": 10,
    "booleano": true,
    "stringValue": "10.5"
  },
  "LIST": {
    "array": [
      "c",
      "t",
      "m",
      "a"
    ],
    "stringField": "123",
    "arrayFirstItem": "c",
    "arrayLastItem": "a",
    "fieldToList": [
      "123"
    ],
    "orderedArray": [ "a", "c", "m", "t" ]
  }
}
```

Screenshot: 

![Screenshot 2023-05-16 140247](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/32cb5a34-f27d-4dda-80bc-98e4333a03fb)


# Wildcard

## & 

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

Usage: RHS
Operation: shift

Example:

Input JSON

```
{
  "name": "Client Example",
  "email": "client-example@email.com"
}
```

And we need this data in an object called "client":

```
{
  "client": {
    "name": "Client Example",
    "email": "client-example@email.com"
  }
}
```
Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "name": "client.&",
      "email": "client.&"
    }
  }
]
```

In &, we take the values of fields "name" and "email" than we assign it to anothers fields called "name" and "email" inside a "client" object. Thus we create a new JSON keeping the input fields structure of the input JSON.

Screenshot: 

![Screenshot 2023-05-16 140936](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/3a0c5a9f-076f-401b-8656-7c5cb3129fed)


## * (asterisk)

The asterisk wildcard traverses and reads each element in the source JSON at the level of the preceding search specification. Typically, the asterisk wildcard will return an array of features/elements.

Usage: LHS
Operations: shift, remove, cardinality, modify-default-beta e modify-overwrite-beta

Example:

Input:

```
{
  "name": "Customer Example",
  "email": "cliente-exemplo@email.com",
  "document": "1234567890",
  "birthDate": "10/31/1990",
  "address": "Customer Example Street"
}
```
And we need this data in an object named "customer", but we need to change the "document" field to a field named "ssn":

```
{
  "customer": {
    "name": "Customer Example",
    "email": "client-example@email.com",
    "document": "1234567890",
    "birthDate": "10/31/1990",
    "address": "Customer Example Street"
  }
}

```
Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "*": "customer.&",
      "document": "customer.ssn"
    }
  }
]
```

Using the wildcard * next to & means that for each field that * finds, & will keep its name and value. This combined use of wildcards is very useful as it allows us to manipulate a JSON without the need to know and declare its content.

Screenshot:

![Screenshot 2023-05-16 141445](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/43a6c9f6-2a3b-4612-8b00-5882c8ef9e44)


## @

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

Usage: LHS e RHS
Operations: shift (LHS e RHS), modify-overwrite-beta (RHS) e modify-overwrite-beta (RHS).


* Shift example:

```
{  
    "key": "code",  
    "value": "123-ABC"
}
```
And we need to group them into a "product" object, relating the "key" field to the "value" field:

```
{  
    "product": {    
        "code": "123-ABC"  
    }
}
```
Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]

```
Screenshot:

![Screenshot 2023-05-16 141940](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/f47d83eb-a8ae-431a-9846-10be369f3271)


* modify-default-beta e modify-overwrite-beta examples:

We have a JSON containing isolated Product's information:

```
{
  "product": {
    "name": "Produto A",
    "price": 10
  },
  "manufacturer": "Company A"
}
```
And we need the "product" object to contain a "company" field with the value of the "manufacturer" field, which is outside "product":

```
{
  "product": {
    "name": "Product A",
    "price": 10,
    "company": "Company A"
  },
  "manufacturer": "Company A"
}
```

The transformation will be:

```
[
  {
    "operation": "modify-default-beta",  //for modify-overwrite-beta 
    "spec": {                            //we'd have the same transformation
      "produto": {                       <- level 2   
        "company": "@(2,manufacturer)"   <- level 1 
      }
    }
  }
]
```
What we did was create a field named "company" and assign the value of the field "manufacturer" in it. For that we went up to level 2 to be able to see the "manufacturer" field and thus get its value.

The difference between modify-default-beta and modify-overwrite-beta is that in modify-default-beta the inclusion of the "company" field is only made if there is no other field named "company" within "product".

For modify-overwrite-beta, the company field will be included even if the "company" field already exists within "product". As the name overwrite suggests, if the content we want to add already exists in the input JSON, it will always be overwritten.

Screenshot:

![Screenshot 2023-05-16 142230](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/0f83e267-6567-4b1a-942a-152dabf671a5)


## $

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

Usage: LHS
Operations: shift

Example: We have a input JSON containing product's data:

```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```
And we need a JSON to know what product information is being provided:

```
{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
```

Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
```
What we did was select all (*) the fields of the object "product", then take the name ($) of each one of them and assign them to a list named "product". That way we can get the name of each field and not their values.

![Screenshot 2023-05-16 142718](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/855ac20c-c1d4-4670-916a-1f7c8e4ee67e)


## #

If used in LHS, it has the function of entering values ​​manually in the output JSON.
In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Usage: LHS e RHS
Operations: shift

LHS example:

```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "weight": 25 
  } 
}
```
And we need a JSON that contains product name, value, weight and category information:

```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "category": "CATEG-1", 
    "weight": 25 
  } 
}
```

Transformation

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#DEFAULT-CATEGORY": "product.category"
      }
    }
  }
]
```

However, the input JSON never provides category information, so we need to manually add this field:
The value contained after the wildcard # will always be assigned to the field declared in the RHS, which in our case is the "category" field within the "product" object.


Screenshot:

![Screenshot 2023-05-16 143257](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/0d8d2608-f03d-4a0b-afbe-359f1f6a3884)


* RHS Example:

We have an input JSON containing a list of products:

```
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```
And we just need to change the name of the field "value" to "price":

```
{  "pr{
  "products": [
    {
      "code": "PROD-A",
      "price": 10
    },
    {
      "code": "PROD-B",
      "price": 20
    }
  ]
}
```
Our transformation will be:

```
[
  {
    "operation": "shift",
    "spec": {
      "products": {                      <- level 2 
        "*": {                           <- level 1    
          "code": "products[#2].&",      <- level 0

          "value": "products[#2].price"  <- level 0 
        }
      }
    }
  }
]

```
in "code": "products [# 2]. &" We are taking the value from the "code" field and throwing it to another "code" field within a list named "products", and in "value": "products [# 2] .price" we take the value from the "value" field and throw it into a field named "price" within the same "products" list.

However, when creating the list "products" we will look 2 levels above (level of the list "products") and the way that each item is grouped in "product list", this grouping will be maintained in the new "products" list.

Screenshot:

![Screenshot 2023-05-16 143833](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/08726a34-7b15-41e2-ae67-58b1f696d856)

## | (pipe)

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

Usage: LHS
Operations: shift

Example:

Input JSON

```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```
And we need a JSON of the following structure:

```
{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

However, in the input JSON, there is the possibility that the field "fullName" comes with the name "customerName", so we need the transformation to be prepared to recognize the two possibilities:

```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]

```


Screenshot:

![Screenshot 2023-05-16 144214](https://github.com/pushprajsinghjadoun/training-assignment/assets/58342922/5effb657-d17b-4cf2-9b69-621d74693a3d)


# Advantages:

1. Simplified JSON transformation: JOLT provides a simple and intuitive way to transform JSON data from one structure to another. It uses a JSON specification called a "JOLT specification" to define the transformation rules. This makes it easier to map and convert JSON data between different formats.

2. Flexibility and extensibility: JOLT supports a wide range of transformation operations, including basic transformations like renaming fields, filtering data, flattening nested structures, and more complex operations like grouping, sorting, and aggregating data. It also allows you to define custom transformation functions, enabling you to handle complex transformation requirements.

3. Scalability: JOLT is designed to handle large JSON datasets efficiently. It leverages the power of Java's multithreading capabilities, making it suitable for processing large volumes of data and achieving high performance.

4. Lightweight and easy integration: JOLT is a lightweight library with a minimal footprint, making it easy to integrate into existing Java applications. It doesn't have many external dependencies, simplifying the deployment process.

5. JSON compatibility: JOLT is specifically designed for working with JSON data, so it understands the JSON structure and provides transformation operations that are tailored to JSON. This ensures that the transformation process is efficient and accurate, preserving the integrity of the JSON data.

6. Open-source community: JOLT is an open-source library, which means it benefits from an active community of developers contributing to its development and maintenance. You can find resources, documentation, and examples provided by the community, making it easier to learn and use the library effectively.


# Disadvantages 

1. Learning curve: JOLT requires learning its specific syntax and concepts, such as the JOLT specification format and the available transformation operations. This learning curve might be steep for developers who are not familiar with JOLT or JSON transformation libraries in general. It may require some time and effort to understand and apply the library effectively.

2. Limited programming language support: JOLT is primarily designed for Java-based applications, which means it may not be the best choice if you're working with a different programming language. While there are some community-developed ports and wrappers for other languages, the official support and documentation might be focused on Java.

3. Lack of graphical user interface (GUI): JOLT is a programmatic library and does not provide a graphical user interface for designing or visualizing transformations. This means that transformation rules need to be defined in the JOLT specification format, which can be less intuitive for those who prefer a visual approach.

4. Limited error handling: JOLT does not provide robust error handling mechanisms out of the box. When encountering errors during transformation, it may throw exceptions that need to be handled by the developer. Proper error handling and debugging can require additional effort and custom coding.

5. Transformation complexity: While JOLT offers a wide range of transformation operations, complex transformations involving intricate logic or data dependencies may require additional effort to implement. The transformation rules can become complex and hard to maintain, especially for large and highly nested JSON structures.

6. Dependency management: Although JOLT is a lightweight library, it still requires dependency management within your project. This means you need to ensure that the appropriate JOLT library version and its dependencies are properly managed and integrated into your application's build system.

# Alternatives for Jolt:

* **Jackson**: Jackson is a popular JSON library for Java that includes a data binding API and a streaming API for handling JSON data. It supports various JSON transformations, such as filtering, adding, deleting, and modifying fields in JSON data.

* **Gson**: Gson is a lightweight JSON library for Java that provides a simple API for converting Java objects to and from JSON format. It supports various types of JSON transformations, such as renaming, excluding, and custom serialization.

* **JsonPath**: JsonPath is a library that provides a simple API for extracting data from JSON documents using XPath-like expressions. It allows developers to query JSON data and extract specific fields from it.

* **JQ**: JQ is a command-line tool and JSON processor that provides a simple and expressive language for filtering and transforming JSON data. It supports various transformations, such as filtering, mapping, and grouping.

* **JSONata**: JSONata is a query and transformation language for JSON data that provides a simple and intuitive syntax for working with JSON data. It supports various types of transformations, such as filtering, mapping, and aggregating.


# Why Jolt Exists

Aside from writing your own custom code to do a transform, there are two general approaches to doing a JSON to JSON transforms in Java.

1. JSON -> XML -> XSLT or STX -> XML -> JSON

Aside from being a Rube Goldberg approach, XSLT is more complicated than Jolt because it is trying to do the whole transform with a single DSL.

2. Write a Template (Velocity, FreeMarker, etc) that take hydrated JSON input and write textual JSON output.

With this approach you are working from the output format backwards to the input, which is complex for any non-trivial transform. Eg, the structure of your template will be dictated by the output JSON format, and you will end up coding a parallel tree walk of the input data and the output format in your template. Jolt works forward from the input data to the output format which is simpler, and it does the parallel tree walk for you.


# Performance

The primary goal of Jolt was to improve "developer speed" by providing the ability to have a declarative rather than imperative transforms. That said, Jolt should have a better runtime than the alternatives listed above.

Work has been done to make the stock Jolt transforms fast:

1. Transforms can be initialized once with their spec, and re-used many times in a multi-threaded environment.
We reuse initialized Jolt transforms to service multiple web requests from a DropWizard service.

2. "*" wildcard logic was redone to reduce the use of Regex in the common case, which was a dramatic speed improvement.

3. The parallel tree walk performed by Shiftr was optimized.

Two things to be aware of :

1. Jolt is not "stream" based, so if you have a very large Json document to transform you need to have enough memory to hold it.

2. The transform process will create and discard a lot of objects, so the garbage collector will have work to do.



# Important question and answer.

### 1. Difference between default,modify-default-beta,modify-overwrite-beta operation.

In default operation preserves the input JSON structure and values in the output JSON without any modifications, if the key does not present in input JSON which we specific inside default operation then this key and value is included in a output JSON. In default operation we are not able to use function in it.

for example

Input JSON
```
{
  "name": "John",
  "age": 30,
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "country": "USA"
  }
}
```

Jolt Spec

```
[
  {
    "operation": "default",
    "spec": {
      "email": "john@gmail.com"
    }
  }
]
```


Output

```
{
  "name" : "John",
  "age" : 30,
  "address" : {
    "street" : "123 Main St",
    "city" : "New York",
    "country" : "USA"
  },
  "email" : "john@gmail.com"
}

```


In modify-default-beta

It is work same as default operation, in addition we can use functions in it.Modify-Default-Beta operation selectively modifies specific parts of the input JSON while preserving the rest unchanged.

Input 

```
{
  "name": "John",
  "lastname": "Smith",
  "age": 30,
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "country": "USA"
  }
}
```


Jolt Spec

```
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "FullName": "=join(' ',@(1,name),@(1,lastname))"
    }
  }
]

```

Output

```
{
  "name" : "John",
  "lastname" : "Smith",
  "age" : 30,
  "address" : {
    "street" : "123 Main St",
    "city" : "New York",
    "country" : "USA"
  },
  "FullName" : "John Smith"
}

```


In modify-overwrite-beta, It modify all the values of key which is specified in jolt specification.Modify-Overwrite-Beta operation replaces the entire input JSON structure with the modified elements defined in the Jolt specifications, discarding the rest.

for example 

Input JSON

```
[
  {
    "name": "John",
    "lastname": "Smith",
    "age": 30,
    "address": {
      "street": "123 Main St",
      "city": "New York",
      "country": "USA"
    }
  },
  {
    "name": "Jos",
    "lastname": "Buttler",
    "age": 30,
    "FullName": "Jos",
    "address": {
      "street": "123 Main St",
      "city": "New York",
      "country": "USA"
    }
  }
]
```


Jolt Spec

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "*": {
        "FullName": "=join(' ',@(1,name),@(1,lastname))"
      }
    }
  }
]

```

Output

```
[ {
  "name" : "John",
  "lastname" : "Smith",
  "age" : 30,
  "address" : {
    "street" : "123 Main St",
    "city" : "New York",
    "country" : "USA"
  },
  "FullName" : "John Smith"
}, {
  "name" : "Jos",
  "lastname" : "Buttler",
  "age" : 30,
  "FullName" : "Jos Buttler",
  "address" : {
    "street" : "123 Main St",
    "city" : "New York",
    "country" : "USA"
  }
} ]

```


### 2. Difference between # and & in shift operation (How level order works in both wildcards).

As per my observation, # and & both can we used to define order in a array, but & is 1 order behind the # for example if level order for & is 2 (&1) then level order for # is (#2). 

for example 

```
{
  "students": [
    {
      "name": "John Doe",
      "age": 23,
      "email": "john.doe@example.com"
    },
    {
      "name": "Jane Smith",
      "age": 25,
      "email": "jane.smith@example.com"
    }
  ]
}
```

Jolt Spec

for &

```
[
  {
    "operation": "shift",
    "spec": {
      "students": {
        "*": {
          "name": "&2.[&1].&"
        }
      }
    }
  }
]
```

for #

```
[
  {
    "operation": "shift",
    "spec": {
      "students": {
        "*": {
          "name": "&2.[#2].&"
        }
      }
    }
  }
]
```

Output (same for both case)

```
{
  "students" : [ {
    "name" : "John Doe"
  }, {
    "name" : "Jane Smith"
  } ]
}

```

### 3. How to remove the single quotes(') from Input JSON value.

We can remove the single quotes from input JSON using regular expression.


Input JSON

```
{
  "text": "2023-05-24 12:11:06.185 google.com i-axcel: phone 'New Launch of software city' on USKANSAS changed from USNYC"
}

```

JOLT spec

```
[
  {
    "operation": "shift",
    "spec": {
      "text": {
        "*'*'*": {
          "$(0,1)|$(0,2)|$(0,3)": "text"
        }
      }
    }
  },
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "text": "=join('',@(1,text))"
    }
  }
]

```

Output JSON

```
{
  "text" : "2023-05-24 12:11:06.185 google.com i-axcel: phone New Launch of software city on USKANSAS changed from USNYC"
}

```

### 4. If else condition

In if condition we specify some condition and if true then some operation performed which we define inside a if condition and false than else condition will be performed. for example

Input JSON

```
{  
    "client": {    
        "name": "Sample client",    
        "age": "32",    
        "maritalStatus": "Single",    
        "country": "Brazil"  
    }
}
```

JOLT SPEC

```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "client.name",
        "country": {
          "Brazil": { // IF CONDITION
            "#Brazilian": "client.citizenship" // IF TRUE THAN THIS CONDITION PERFORMED
          },
          "*": { // ELSE 
            "#Foreigner": "client.citizenship" // THIS CONDITION PERFORMED
          }
        }
      }
    }
  }
]
```

OUTPUT

```
{
  "client" : {
    "name" : "Sample client",
    "citizenship" : "Brazilian"
  }
}
```

### 5. How to escape special chars (. @ $ & \ [  ]).

In order to escape Shiftr special chars, you have to use two backslashes.

for example

Input JSON

```
{
  "comment": "pulled from http://json-ld.org/playground/ example recipe.  Also, Mojitos are good.",
  "@context": {
    "name": "http://rdf.data-vocabulary.org/#name"
  }
}
```

JOLT Spec

```
[
  {
    "operation": "shift",
    "spec": {
      "\\@context": {
        "name": "&1.Name"
      }
    }
  }
]

```


Output

```
{
  "@context" : {
    "Name" : "http://rdf.data-vocabulary.org/#name"
  }
}
```

### 6. Insert a default value in a modify-overwrite-beta operation

We can insert the default value in a modify-overwrite-beta operation with the help of a (_).

For example-

Input JSON

```
{
  "happy": "true",
  "meh": "meh",
  "answer": 42,
  "statistics": [
    {
      "id": "A",
      "min": "2.0",
      "max": "10.0",
      "avg": "7.9"
    },
    {
      "min": "6",
      "max": "6",
      "avg": "6"
    },
    {
      "id": "C"
    }
  ]
}
```

JOLT Spec

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      // convert strings to a boolean, case-insensitive
      "happy": "=toBoolean",
      // meh might not be a boolean, so if it does not evaluate to a boolean
      //  then default in a boolean of false
      "meh": ["=toBoolean", false],
      //
      // convert the number to a String
      "answer": "=toString",
      //
      //
      // Here we want to do some type conversions, and specify
      //  default values for missing data.
      "statistics": {
        "*": {
          // Overwrite min, max, and avg by type converting them.
          // If they don't exist, then fill in default values.
          "min": ["=toInteger", 0],
          "max": ["=toInteger", null],
          "avg": ["=toDouble", null],
          //
          // In this example, min, max, and average "overwrite"
          // is the right thing to do (why the operation is
          //   "modify-overwrite-beta")
          //
          // Note that the 2nd item in the list does not have and "id"
          //  field.
          //
          // Is this instane, we don't actually want to "overwrite" the "id" it exists
          //  but we do want to apply a default if it does not.
          // In the input, the 2nd item in the "statistics" array is missing its id.
          //
          // The solution is to apply a "node level" change of behavior from
          //  "overwrite" to "define", so that we will only fill in the id if it is missing.
          //
          // To do this we prefix the ke, "id", with an underscore, "_".
          "_id": "UNKNOWN"
        }
      }
    }
  }
]

```


Output 

```
{
  "happy" : true,
  "meh" : false,
  "answer" : "42",
  "statistics" : [ {
    "id" : "A",
    "min" : 2,
    "max" : 10,
    "avg" : 7.9
  }, {
    "min" : 6,
    "max" : 6,
    "avg" : 6.0,
    "id" : "UNKNOWN"
  }, {
    "id" : "C",
    "min" : 0,
    "max" : null,
    "avg" : null
  } ]
}

```