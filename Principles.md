### Essence and Artifact

[The "Essence and Artifact" Design Principle](http://essenceandartifact.blogspot.com/2011/03/essence-and-artifact-design-principle.html)

> Understand which constraints are essential and which are artificial. Once the artifacts have been identified, discard as many of them as possible from the design to approach the essential solutions for the problem.

See also: [No Silver Bullet - Essence and Accident in Software Engineering](http://en.wikipedia.org/wiki/No_Silver_Bullet) <cite>Fred Brooks</cite>

### POET

[[POET]] - Principle of Exposure and Transparency

### Simple, Easy, Powerful, Fun (SEPF)
 
- Simple == Immediately obvious
- Powerful includes Composable

### Runtime Speed consistency Principle

No runtime cost should be out of the programmer's control.

### KISS (Keep It Simple Stupid)
- Supporting a wide range of applications should be achieved through a wide range of libraries, not a bloated language.
- Minimize the Language's Axioms; Maximize the Language's Libraries

### Don't Repeat Yourself (DRY)
This more applies to coders using a language, but the language should be designed so it is easy for coders to avoid copy-pasting code.

### Code is Living
There is no final version. Code is constantly updated and evolved. The better the Language + Environment supports this, the better the adoption.

### More Functionality, Less Features
- Defn Feature: any element of the UI or API that has a unique behavior
- Defn Funcitonality: what the software can actually do

### Tell, don't Ask
> Procedural code gets information then makes decisions. Object-oriented code tells objects to do things. <cite>Alec Sharp</cite>

Don't query an object's state and then make decisions. Instead tell the object what to do and let it worry about its own state.

### Law of Demeter
- Only talk to your immediate friends.
Bad Example: 

```ruby
dog.body.tail.wag # (colloquially known as a 'Train Wreck')
```

Instead, use: 

```ruby
dog.express_happiness
```

### Principle of Least Surprise (PLS)
- or 'Principle of least astonishment'
- Modern prog langs quote this as one of their core principles. It basically means things should do what you expect them to - no confusing hidden syntax. Python and Ruby exemplify good practices.

### Boring Work Principle
If your computer based work ever seems boring or redundant, there should be a way to make the computer do it for you.