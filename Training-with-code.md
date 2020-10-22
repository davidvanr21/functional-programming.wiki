# Training

Because I'm new to the Tech-world, I need to exercise a lot with the different types of languages. On the TechTrack site are a few recourses available that I'm going to use.

Things I learned in the first 2 days
Languages we use:
- `HTML` (comfortable)
- `CSS` (comfortable)
- `JS` (I know the basics)
- `MD` (new for me)
- `NPM` (new for me)

Recourses:
- Markdown Basics [link](https://markdown-guide.readthedocs.io/en/latest/basics.html#)

Commands for the Terminal I learned:
- `pwd` (place where the terminal is on that moment)
- `ls` (list of all items in current directory)
- `cd` (change directory)
- `clear` (move written commands upwards)
- `mkdir`/`rmdir` (make/remove directory)
- `touch` (create files > `touch index.html` for example)
- `rm` (remove)
- `git add .`
- `git commit -m '<message>'`
- `git push`
- `git pull`


# Fun Fun Function training
##Overall
In this videos we will practise with a few different Higher Order Functions
Part 1 is about "filter" and "reject" (and find)
Part 2 is about "map

All this functions are based on list-transformation. They turn your list into something else. 

## Part 1 - Filter
Functions are values

Basic function

```jsx
console.log('Fun Fun Function')

var triple = function(x){
    return x*3
}

var waffle = triple
console.log(waffle(30))
```

Result in console === "90"

*Exercise filtering data*

First I made this array which is a variable with an array. It contains the kind of animal and a name that is given by each animal.

```jsx
console.log('Fun Fun Function - Animals')

var animals = [
    {name: 'Fluffykins',    species: 'rabbit'},
    {name: 'Caro',          species: 'dog'},
    {name: 'Hamilton',      species: 'dog'},
    {name: 'Harold',        species: 'fish'},
    {name: 'Ursula',        species: 'cat'},
    {name: 'Jimmy',         species: 'fish'},
]
```

The code we will use to filter the dogs out of the complete array would look like this:

```jsx
var dogs = animals.filter(function(animal){
    return animal.species === 'dog'
})
```

The second codeline is easy to understand because the system will look for the species with the name 'dog'. === means equal value and equal type ([source](https://www.w3schools.com/js/js_comparisons.asp))

You can split the code in two seperete parts. That will look like this:

```jsx
var isDog = function(animal){
    return animal.species === 'dog'
}

var dogs = animals.filter(isDog)
```

The var isDog is just a function that checks of an object is a dog. It had nothing to do with filtering yet. The var dog will handle the filtering of the object.

It's also possible to do the exact opposite. By this I mean filtering all the objects except the dogs. You can use the "reject" in stead of "filter".

```jsx
var otherAnimals = animals.reject(isDog)
```

So what are we seeing when we console.log the "dogs" variable? This is what will appear in the console:

<img width="467" alt="Screenshot 2020-10-22 at 12 32 05" src="https://user-images.githubusercontent.com/50579850/96862613-00f1d300-1466-11eb-865f-f2688e4ad564.png">

But now I just want to see the name of the dogs. How could we do this?

First I tried this method. But it won't work here because it will nog select the parts within the arrays of the name and species. But it will look voor the entire codeline. First I thought it will pick only the "name" of the array because I've set "0" in the codeline.

```jsx
console.log(dogs.slice(0))
```

To come up with a good codeline, I am writing exactly what I want the code to do:

*From the variable "animals" I want to show the "name" of the "species" that are equal to "dog".*

I askes Chelsea Doeleman to help me out. She came with the next code:

```jsx
console.log(dogs.map(dog => dog.name))
```

With this codeline, the browser will loop all dogs and will only show the names next. So this is what you'll see in the console:

<img width="463" alt="Screenshot 2020-10-22 at 12 51 33" src="https://user-images.githubusercontent.com/50579850/96862534-e3246e00-1465-11eb-86d4-09c36c11a316.png">

## General theory

What are higher functions good for?

- Composition > small functions into other functions

Call-back functions

Filter will loop trough each item of the array
You can use the function "find" to get a result of 1 array.

## Part 2 - Maps
Also like a filter, it goed through an array. But unlike "filter" it doesn't throw the objects away, instead it transforms them.
We will use the same animals array as in part 1.
Because "map" is also a function on the array object, we can use it like this:
```jsx
var names = animal.map()
```
To get al the names visual in the console, the following code is required:
```jsx
var names = animals.map(function(animal){
    return animal.name
})
```
U can expend the code a little bit by adding the next couple of things

```jsx
var names = animals.map(function(animal){
    return animal.name + ' is a ' + animal.species
})
```
Then what you would see in the console is:

<img width="456" alt="Screenshot 2020-10-22 at 14 36 59" src="https://user-images.githubusercontent.com/50579850/96872607-208ff800-1474-11eb-9498-3b428d6f92d2.png">

### Arrow functions
It can be easier by using arrow functions. It works like this:
```jsx
var names = animals.map((animal) => animal.name)
```

## Part 3 -  Reduce

An method you can use for different kind of actions. In the example from the video we used "reduce" and "sum" to sum up all the amount values.
```jsx
var orders = [
    { amount: 250 },
    { amount: 400 },
    { amount: 100 },
    { amount: 325 }
]

var totalAmount = orders.reduce((sum, order) => sum + order.amount, 0)

console.log(totalAmount);
```

In the console we will see the total sum of 1075.

## Part 4 - Advanced Reduce

