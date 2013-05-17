### M.I.P. Ideas 
M - Model-based-programming, I - interactive execution, P - POET (full-stack)

#### Sample values log

As you program and IE your code, it will be automatically logging the values of all inputs and outputs. It could further keep a short history of values which represent the spectrum of possibilities and store it in the Model as meta-data.

``` ruby
def fibonacci(i)
  i <= 2 ? 1 : fibonacci(i-1) + fibonacci(i-2)
end
```

``` ruby
def fibonacci(i) # IDE shows: 'i' samples: [1, 2, 6, 15]
  i <= 2 ? 1 : fibonacci(i-1) + fibonacci(i-2)
end # IDE shows: return samples: [1, 2, 8, 233]
```

Also, as you are coding and it executes your unfinished, buggy code, it may get some invalid values. You could remove them from the samples, possibly explicitly marking them as invalid (which could be used in tests).


``` ruby
def fibonacci(i)
  ...
end # IDE shows: return valid samples: [1, 2, 8, 233], invalid samples: [0, 4]
```


#### Show Logical Deductions

``` ruby
if i <= 3
  ... # IDE shows: i <= 3
else
  ... # IDE shows: i > 3
end
```