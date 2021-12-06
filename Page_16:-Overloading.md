# Definition:
Overloading is a programming feature which allows us to have more than one function with the same name but different parameter lists. This gives our functions an added layer of versatility.

```
void display(int var1, double var2){
   // code
}
void display(double var){
   //code
}
void display(int var){
   //code
}

int main() {
int a = 5;
double b = 5.5;

display(a);
display(b);
display(a, b);
}
```
