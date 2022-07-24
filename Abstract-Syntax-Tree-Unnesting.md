# 910pm 7/22/2022

`{"type":"Program","body":[{"type":"CallExpression","name":"subtract","args":[{"type":"NumLiteral","value":"2"},{"type":"NumLiteral","value":"2"}]}]}`

Better readability:
```
{   "type":"Program",
    "body":[
          { "type":"CallExpression",
            "name":"subtract",
            "args":[
                { "type":"NumLiteral",
                  "value":"2"},
                { "type":"NumLiteral",
                  "value":"2"}
                ]
          }
      ]
}
```
About 5 hours ago, I found a solution to the terminal not displaying objects / arrays inside objects / arrays. But the string tree is unreadable since everything is on 1 line. I'll need to write an algorithm to un-flatten the ast to make it more readable. 

### 117am 7/24/2022 Sunday 

indenter alg solution here

```
Stack overflow
var arr = ["Jani","Hege","Stale","Kai Jim","Borge"];

console.log(arr); // Jani, Hege, Stale, Kai Jim, Borge

//the rest of the elements will move to the right to make room for the new element at this index
arr.splice(2, 0, "Lene");
console.log(arr); // Jani, Hege, Lene, Stale, Kai Jim, Borge

```
// split every letter in string into an item in our array
let newArray = string.split('');

### 6ish am 
Designing algorithm.

### 123pm
This needs more work.
```
let arranger = boriates.split('')

console.log(arranger.length) //28  0..27


arranger.splice(arranger.indexOf("{") + 1, 0,"\t")
arranger.splice(arranger.indexOf("{") + 1 ,0,"\n") // { indent


arranger.splice(arranger.indexOf(",") + 1, 0,"\t")
arranger.splice(arranger.indexOf(",") + 1, 0,"\n") // , newline


arranger.splice(arranger.indexOf("[") + 1, 0,"\t")
arranger.splice(arranger.indexOf("[") + 1, 0,"\n") // [ indent


arranger.splice( arranger.indexOf("]") ,0,"\n") // ] newline
arranger.splice( arranger.indexOf("]") ,0,"\t")  //] indent


arranger.splice( arranger.indexOf("}") ,0,"\n") // } newline

var shuffled = arranger.join("")
console.log(shuffled)

```

### 223pm Algorithm visualization
![20220724_142001](https://user-images.githubusercontent.com/107377652/180660773-0127a253-330a-4b74-8d63-74e69dd120b7.jpg)

*This is a string problem*

[*Define Alg rules here*](https://users.cs.duke.edu/~reif/courses/alglectures/skiena.lectures/lecture6.2.pdf)\
In case you don't know what an algorithm is, [click here.](https://www.programiz.com/dsa/algorithm)

### 255pm Rules Defined.
* `\n` is constant. always present for every shift. use `\n` when either `{` , `[` , `}` , `]` or `,` are found
* `\t` is not constant
    * Add 1 `\t` when `{` or `[` is found
    * Subtract 1 `\t` when `}` or `]` is found
    * Hold all `\t` s when `,` is found
* Skip through all other characters