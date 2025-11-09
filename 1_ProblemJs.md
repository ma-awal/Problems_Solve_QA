## Basic Javascript

#### 1.Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

```javascript
var nums = [2, 7, 11, 15],
  target = 9;
// Output: [0,1]

var twoSum = function (nums, target) {
  let map = {};

  for (let i = 0; i < nums.length; i++) {
    let num = nums[i];
    let pair = target - num;

    if (map[pair] !== undefined) {
      return [map[pair], i];
    }

    map[num] = i;
  }
};
```

#### 2 Write a function that takes a string as input and returns the string reversed.

```javascript
// Input: "hello"
// Output: "olleh"
//Method 1:

function reverseString(str) {
  return str.split('').reverse().join('');
}

console.log(reverseString('hello'));


// Method2:
 function reverseString(str){
   let reverse=''
   for(let i=str.length-1,i>=0, i--){
    reverse+=str[i]
   }
   return reverse
 }
 console.log(reverseString("hello"))
```

#### 3. Write a function that checks if a given string is a palindrome.

A palindrome is a word, number, phrase, or sequence that reads the same backward as forward.

```javascript
//Input: "madam"
// Output: true

// Input: "hello"
// Output: false

//Methode1
function isPalindrom(str) {
  return str === str.spilt('').reverse().join('');
}
console.log(isPalindrome('madam'));

// Methode2
function isPalindrom(str){
    let reverse=''
    for(let i=str.length-1, i>=0, i--){
        reverse+=str[i]
    }
    if(str===reverse){
        return true
    }else{
        return false
    }
}
console.log(isPalindrome("kabab"))
```

#### 4. Find the factorial of a number

```javascript
//Formula
// n!=n*(n-1)*(n-2)*...*1
// Example: 5!=5*4*3*2*1=120

// using Loop
function factorial(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
}

console.log(factorial(5)); // Output: 120

// using reduce
function factorial(n) {
  return n === 0
    ? 1
    : [...Array(n)].map((_, i) => i + 1).reduce((a, b) => a * b);
}

console.log(factorial(5)); // Output: 120
```

#### 5. Find the largest/smallest number in an array

```javascript
//Math functions
let numbers = [10, 5, 20, 8, 15];

let largest = Math.max(...numbers);
let smallest = Math.min(...numbers);

console.log('Largest:', largest); // Output: 20
console.log('Smallest:', smallest); // Output: 5

// Loop
function findLargestSmallest(arr) {
  let largest = arr[0]; // প্রথম উপাদানকে ধরে নিচ্ছি
  let smallest = arr[0];

  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > largest) {
      largest = arr[i];
    }
    if (arr[i] < smallest) {
      smallest = arr[i];
    }
  }

  return { largest, smallest };
}

let numbers = [10, 5, 20, 8, 15];
let result = findLargestSmallest(numbers);

console.log('Largest:', result.largest); // Output: 20
console.log('Smallest:', result.smallest); // Output: 5

//reduce
let numbers = [10, 5, 20, 8, 15];

let largest = numbers.reduce((max, num) => (num > max ? num : max), numbers[0]);
let smallest = numbers.reduce(
  (min, num) => (num < min ? num : min),
  numbers[0]
);

console.log('Largest:', largest); // Output: 20
console.log('Smallest:', smallest); // Output: 5
```

####

```javascript

```

####

```javascript

```

####

```javascript

```
