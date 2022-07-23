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

