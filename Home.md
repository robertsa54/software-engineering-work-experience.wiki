**Variables and Strings**

read-only variables = val
variables that can be changed during the code = var

to evaluate a piece of code in a template expression, place the code within curly braces {} after the dollar sign $
`fun main() {
    val name = "Mary"
    val age = 20
    // Write your code here
    println ("$name is $age years old")
}`

**Basic Types**

+=, -=, *=, /=, and %= are all augmented assignment operators.

![image](https://github.com/robertsa54/software-engineering-work-experience/assets/148204580/ae5c3200-1c01-43e4-b4d6-a57a7558151e)

to declare a variable without initializing it, specify its type with :

`fun main() {
    val a: Int = 1000
    val b: String = "log message"
    val c: Double = 3.14
    val d: Long = 100_000_000_000_000
    val e: Boolean = false
    val f: Char = '\n'
}`

**Collections**

![image](https://github.com/robertsa54/software-engineering-work-experience/assets/148204580/f624cdd3-f838-403b-ab8b-1b8683cfa445)

List: 
to create a read-only list, use the listOf()
to create a list that can be changed during the program, use the mutableListOf()
when creating lists, Kotlin can infer the types of items stored. to declare the type explicitly, add type with <> after the list declaration

lists are order so to access an item in a list, use the indexed access operator []:
to get the first or last item in a list, you use .first() or .last() functions respectively:
to find out then number of items in this list, you can use the .count function
to check if an item is in a list, use the in operator
to add or remove items from a mutable list, use .add() and .remove() functions respectively

Set:
to create a read-only set, use the setOf function
to create a mutable set, use the mutableSetOf function
when creating lists, Kotlin can infer the types of items stored. to declare the type explicitly, add type with <> after the list declaration
as sets are unordered, you cant access an item at a particular index
to check if an item is in a list, use the in operator
to add or remove items from a mutable list, use .add() and .remove() functions respectively

Map:
every key in a map must be unique so that Kotlin can understand which value you want to get
you can have duplicate values in a map
to create a read-only map use the mapOf function
to create a mutable map, use the mutableMapOf function
when creating lists, Kotlin can infer the types of items stored. to declare the type explicitly, add type with <> after the list declaration. for example, MutableMap<String, Int> the keys have type String and the values have type Int. Easiest way to make maps is to use "to" between each key and its related value
maps are ordered so to access an item in a map, use the indexed access operator []:
to find out then number of items in this map, you can use the .count function
to add or remove items from a mutable map, use .put() and .remove() functions respectively





((request.internet || request.tv) && (request.mobile || request.landline)) {
      println("I would route to both the Telecoms and Broadband department")

(request.mobile || request.landline) {
      println("I would route to Telecoms department")

(request.internet || request.tv) {
      println("I would route to Broadband department")