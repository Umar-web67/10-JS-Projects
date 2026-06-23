// No:01
const learnersName = "hussain";
let learnersAge = 161;
const learnersCity = "karachi";

console.log(`Name: ${learnersName}, Age: ${learnersAge}, City: ${learnersCity}`);
// No:02
const name = "hussain";
const age = 16;
const isStudent = true;
const id = 26-471
let score;

console.log(
    `name is ${typeof name}, age is ${typeof age}, isStudent is ${typeof isStudent}, id is ${typeof id}, score is ${typeof score}`,
);
// No:03
const Value1 = 8;
const Value2 = 3;

const sum = Value1 + Value2;
const difference = Value1 - Value2;
const product = Value1 * Value2;
const quotient = Value1 / Value2;
const isValue1Greater = Value1 > Value2;

console.log(
  `Sum: ${sum}, Difference: ${difference}, Product: ${product}, Quotient: ${quotient}, Is Value1 greater? ${isValue1Greater}`,
);
// No:04
const rawAge = "16";
const age = Number(rawAge);
const isActive = Boolean(1);

console.log(
  `Converted age: ${age}, age type: ${typeof age}, isActive: ${isActive}`,
);
// No:05
const name = "Hussain";
const age = 16;
const city = "karachi";

console.log(
  `My name is ${name}, I am ${age} years old, and I live in ${city}.`,
);
// No:06
const score = 83;

if (score >= 90) {
  console.log("Grade: A - Excellent work");
} else if (score >= 75) {
  console.log("Grade: B - Good job");
} else {
  console.log("Grade: Needs improvement");
}
// No:07
for (let number = 1; number <= 10; number++) {
  const type = number % 2 === 0 ? "even" : "odd";
  console.log(`${number} is ${type}`);
}
// No:08
for (let row = 2; row <= 5; row++) {
  for (let column = 1; column <= 3; column++) {
    console.log(`${row} x ${column} = ${row * column}`);
  }
}
// No:09
function greet(name, city = "") {
  if (city) {
    return `Hello, ${name} from ${city}!`;
  }

  return `Hello, ${name}!`;
}

console.log(greet("hussain"));
console.log(greet("Zara", "Lahore"));
// N0:10
const addNumbers = (firstNumber, secondNumber) => {
  return firstNumber + secondNumber;
};

console.log(`Sum: ${addNumbers(6, 4)}`);
