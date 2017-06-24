
class person: 
    # This is constructor  or method 
    def __init__(self,name):

        self.name = name 
    
    # Sample method     
    def say_Hello(self):

        print('Hello , i am Krishna', self.name)
        
# passing gattupalli to method 
p = person("Gattupalli")

p.say_Hello()