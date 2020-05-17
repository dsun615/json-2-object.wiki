
***
## Example 1 - String JSON to Custom Object
    import jsontoobject as jo

    class Student:
        def __init__(self):
            self.firstName = None
            self.lastName = None
            self.courses = [Course('')]

    class Course:
        def __init__(self, name):
            self.name = name

    data = '''{
    "firstName": "James",
    "lastName": "Bond",
    "courses": [{
        "name": "Fighting"},
        {
        "name": "Shooting"}
        ]
    }
    '''

    model = Student()
    result = jo.deserialize(data, model)
    print(result.courses[0].name)

## Example 2 - JSON Dictionary to Custom Object
    import jsontoobject as jo
    import json 

    class Student:
        def __init__(self):
            self.firstName = None
            self.lastName = None
            self.courses = [Course('')]

    class Course:
        def __init__(self, name):
            self.name = name

    data = '''{
    "firstName": "James",
    "lastName": "Bond",
    "courses": [{
        "name": "Fighting"},
        {
        "name": "Shooting"}
        ]
    }
    '''

    model = Student()
    d = json.loads(data)
    result = jo.deserialize(d, model)
    print(result.courses[0].name)


## Notes

* The model class can have default values or have None assigned to it. However, a custom object attribute should be assigned. See Example 1. The courses attribute is a list and should have one custom object appended to the list. If it's not a list, then assign as normally would.
* Be aware that the deserializer will populate all nested custom object attributes.