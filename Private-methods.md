[The Deep Synergy Between Testability and Good Design](http://vimeo.com/15007792)

His first example shows that an "iceberg" class (a class with more private methods than public methods) is bad design. It certainly is hard to test. His answer of good design is to factor out the private methods into separate classes with instances pointed to by private members. 

Is it reasonable to take the extreme position that all private methods are bad?

If you can hide private implementation inside a *private member variable*, then you achieve the goal of keeping things private, but you didn't require any private methods.