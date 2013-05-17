# Poetic Failure

### Tuesday, April 9th, 2013

Fixing the soap protocol to centrics from Imikimi.

Jason Strutz and I spent 4 hours trying to figure out why a deeply internal data structure in someone else's gem (nokogiri) was throwing exceptions. Turns out Shane overrode array#to_hash long ago, and nokogiri was using that method. This was bade coding on Shane's part when he was a junior Ruby dev.

We had a stack trace to the bad object, but we didn't think to track down the code that generated the bad object. Even when we did, it wasn't easy. Once we did, the rest was simple. We just renamed Shane's to_hash method to something unique and updated the few places in our code-base that depended on its alternative semantics.