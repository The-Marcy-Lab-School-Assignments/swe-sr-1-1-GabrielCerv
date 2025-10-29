# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

[Replace with your explanation of the concept with an analogy]

Check out this example:

```js
// Add your example here 


According to MDN: a function is a block of code designed to perform a particular task. It’s a reusable set of instructions that can be called or invoked whenever you need it in your program.
```
You can think of a function like a recipe in a cookbook. The recipe lists the ingredients it needs(parameters) and the steps to follow (code block). Whenever you want to make that dish, you do not have to figure it out from scratch you would just follow the same recipe again. In the end, the return value is like your finished meal.
```
Code example: 
```
```js
const addNumbers = (a, b) => {
  return a + b;
};

addNumbers(3, 5);
```
In this code example, we created an arrow function called addNumbers. The (a, b) are the parameters, like ingredients you will use inside the recipe. The {} holds the code block, which contains the steps for what the function does. The return a + b; line is the return statement, sending the finished “meal” (in this case, the sum) back when the function runs.

When we write addNumbers(3, 5);, we call or invoke the function. That is like deciding to follow the recipe you gather your ingredients, run through the steps, and get your final result.
```

[Replace with your explanation of the example and explanation of the syntax]
