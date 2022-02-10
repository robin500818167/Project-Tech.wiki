# Front-end (blok web) JavaScript refactor to ES6

## Old
`function myFunction() {
  var x = document.getElementById("dropdown");
  if (x.style.display === "block") {
    x.style.display = "none";
  } else {
    x.style.display = "block";
  }
}
`

## New
`const myFunction() => {
  const x = document.getElementById("dropdown");
  if (x.style.display === "block") {
    x.style.display = "none";
  } else {
    x.style.display = "block";
  }
}`

# Datatypes cardio on CodePen
`/********************/
/* DATATYPES PART 1 */
/********************/

// Change this to a boolean!
let aBoolean = true;

// Change this to a string!
let aString = "true"; 

// Change this to a number!
let aNumber = 0;

// Change this to a variable with no value!
// The variable does have to exist though.
let aNull = null;

// Change this variable to undefined. 
// This can be done multiple ways!
let isUndefined;

/********************/
/* DATATYPES PART 2 */
/********************/

// Change this variable to an array.
// Make sure the array contains at least 5 numbers!
let isArray = [1, 2, 3, 4, 5];

// Change this variable to an object.
// Make sure this object contains at least three properties!
// Add the property "frontEnd" with the value "is fun" as a string as the final assignemnt!
let isObject = {
	frontEnd: "is fun",
	backEnd: "less fun",
	ProjectTech: "medium"
};`

