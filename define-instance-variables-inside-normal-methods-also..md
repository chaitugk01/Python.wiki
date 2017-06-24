

class Student: 
    
    stream = 'cse'
    
    def __init__(self,roll):
        
        self.roll = roll
    
    # set is used add instance of variable     
    def setAddress(self,address):
        self.address = address 
    
    # get is used to retrieve variable     
    def getAddress(self):
        return self.address
        
a = Student(215)

a.setAddress('Banglore, India')

print(a.getAddress())

# output is banglore , india 