
class Person(object):
    
    def __init__(self,name):
        self.name = name
        
    def getName(self):
        return self.name
        
    def isEmployee(self):
        return True

# Inherting above class here 

class Employee(Person):
    
    def isEmployee(self): 
        return True
        
emp = Person("Ram")

print(emp.getName() , emp.isEmployee())

emp = Employee("Krishna")

print(emp.getName() , emp.isEmployee())