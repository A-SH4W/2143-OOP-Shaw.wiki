# Definition:
The key word "friend" can be applied to classes or functions in order to allow access to the parent class's private data members.

code example-

class Parent{
int money;   // PRIVATE VARIABLE
public:
friend class child;
}

class child{
// perform action using variable "money"
};