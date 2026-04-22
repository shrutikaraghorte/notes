# Collection
A collection is simply an object that represent a group of objects know as ets elements.

## collection framework
it is a set of interfaces and classes that help to manage group of object

### kay interfaces in collection framework
1. list=an ordered  collection that can contain duplicate elements(ex=ArryList,LinkedList)
2. Set=A collection that cannot cantain duplicate elements(ex=Hashset , TreeSet).
3. map=an interface that represent a collection of key value pair{ex=Hashmap,treemap}

# ArrayList

Arrylist in java is mainly for storing and managing a dynamic list of data.
 
Arrylist is a class from java collection framework that work like an array but more flexible.

# there are following methods of ArrayList following

## 1. Adding elements
```
ArrayList<String> list = new ArrayList<>();
list.add("Apple");
list.add("Banana");
```
## 2.Adds element at specific position
```
list.add(1, "Mango");
```
## 3.Gets element from index
```
System.out.println(list.get(0)); // Apple
```
## 4.Updates element
```
list.set(1, "Orange");
```
## 5.Removes element
```

list.remove(0);          // remove by index
list.remove("Banana");   // remove by value
```
## 6.size()
```

Returns number of elements

System.out.println(list.size());
```

## 7.Checks if element exists
```
list.contains("Apple"); // true or false
```
## 8.Removes all elements
```
list.clear();
```
## 9.Checks if list is empty
```
list.indexOf("Apple");
```

## 10.Returns index of element
```
list.indexOf("Apple");
```

## 11.Loop through ArrayList
```
for(String x : list){
    System.out.println(x);
}
```





```
import java.util.ArrayList;

public class Arrayliat {
    public static void main(String[] args) {
        ArrayList<Integer>list=new ArrayList<>();
                           list.add(20);
                           list.add(10);
                           list.add(50);

                           list.set(2,40 );

                        //    list.add(index 2, Element: 60);

                           for(int x: list){
                            System.out.println(x);
                           }
                        //    System.out.println(list.get(1)) ;
//  System.out.println(list.size());
// for(int i=0;i<list.size();i++){
//     System.out.println(list.get(i));

// }
//  list.remove(2);
// for(int x:list){
//     System.out.println(x);
// }

// System.out.println(list.contains(50));//cheack present or not
//  System.out.println(list.contains(80));     
    }   
}
```
# Comparator in ArrayList
A Comparator in Java is used to sort elements of an ArrayList in a custom way
### it is used 
You want descending order
You want to sort objects (Student, Employee, etc.)
You need multiple sorting conditions

### 1: Sort Integer ArrayList
```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();
        list.add(50);
        list.add(10);
        list.add(30);

        // Ascending
        Collections.sort(list);
        System.out.println(list);

        // Descending using Comparator
        Collections.sort(list, Comparator.reverseOrder());
        System.out.println(list);
    }
}
```
### Sort Custom Object
```
class Student {
    int age;
    String name;

    Student(int age, String name) {
        this.age = age;
        this.name = name;
    }
}
```
Use Comparator
```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<Student> list = new ArrayList<>();

        list.add(new Student(22, "Rahul"));
        list.add(new Student(20, "Amit"));
        list.add(new Student(25, "Neha"));

        // Sort by age
        Collections.sort(list, new Comparator<Student>() {
            public int compare(Student s1, Student s2) {
                return s1.age - s2.age;
            }
        });

        for(Student s : list){
            System.out.println(s.name + " " + s.age);
        }
    }
}
```
## Key Points

Comparator = external sorting logic

Method: compare(obj1, obj2)

Returns:

 0 → equal 
 . >0 → swap

 <0 → no swap

## Sort Integer ArrayList
```
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Integer> list = new ArrayList<>();
        list.add(40);
        list.add(10);
        list.add(30);

        // Descending order using Comparator
        Collections.sort(list, (a, b) -> b - a);

        System.out.println(list);
    }
}
```
output=[40, 30, 10]

#Sort Custom Object
```
class Student {
    int age;
    String name;

    Student(int age, String name) {
        this.age = age;
        this.name = name;
    }
}
```
```
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Student> list = new ArrayList<>();

        list.add(new Student(22, "Rahul"));
        list.add(new Student(20, "Amit"));
        list.add(new Student(25, "Neha"));

        // Sort by age (ascending)
        list.sort((s1, s2) -> s1.age - s2.age);

        for (Student s : list) {
            System.out.println(s.name + " " + s.age);
        }
    }
}
```
### lodic easy Sort by Name
```
list.sort((s1, s2) -> s1.name.compareTo(s2.name));
```
# Link List
Linked List is a collection of elements where each node is connected to the next one using a link

## ex=
```

public class Test {
public static void main(String[] args) {

 // Create empty train
LinkedList<Integer> linkedList = new LinkedList<>();

// Add compartments
linkedList.add(1);        // [1]
linkedList.add(2);        // [1, 2]
linkedList.add(3);        // [1, 2, 3]

// Get element at index 2 → returns 3
linkedList.get(2);        // O(n) - slow, must travel node by node

 // Add at end and front
 linkedList.addLast(4);    // [1, 2, 3, 4]   O(1) fast!
 linkedList.addFirst(0);   // [0, 1, 2, 3, 4] O(1) fast!
 // Peek first and last
 linkedList.getFirst();    // returns 0
  linkedList.getLast();     // returns 4

        // Print list
        System.out.println(linkedList); // [0, 1, 2, 3, 4]

        // Remove all EVEN numbers
        linkedList.removeIf(x -> x % 2 == 0); // removes 0, 2, 4

        System.out.println(linkedList); // [1, 3]

        // LinkedList of Strings
        LinkedList<String> animals = new LinkedList<>(
            Arrays.asList("Cat", "Dog", "Bird")
        );
        System.out.println(animals); // [Cat, Dog, Bird]
    }
}
```
# Vector
A Vector is a dynamic array in Java that can grow or shrink in size automatically
-It is part of the java collection framework
-It is similar to ArrayList, but:

Vector is synchronized (thread-safe)
ArrayList is not synchronized

##### How to Create Vector
```
import java.util.Vector;

Vector<Integer> v = new Vector<>();
```
## Basic Operations
#### 1. Add Elements
```
v.add(10);
v.add(20);
v.add(30);
```

### 2. Access Elements
```
system.out println(v.get(0)); //10
```

### 3. Update Element
```
v.set(1,25);//replace 20 with 25
```
### 4. Remove Element
```
v.remove(2);//remove30
```
### 5.Size
```
System.out.println(v.size());//number of element
```
### 6. Traversal
```
for(int i:v){
    System.out.println(i);
}
```
### ex=
```
import java.util.Vector;
public class Vectorclass{
    public static void main(String[] args) {
        Vector<Integer>v=new Vector<>();
        v.add(10);
        v.add(20);
        v.add(30);
        System.out.println(v);
        v.remove(1);
        System.out.println(v);  
    }
}
```



