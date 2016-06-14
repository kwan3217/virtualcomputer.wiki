== A brief interlude ==
For more detail, you should get a book on computer theory. I like [https://www.amazon.com/Introduction-Computer-Theory-Daniel-Cohen/dp/0471137723/ref=sr_1_1?ie=UTF8&qid=1465920591&sr=8-1&keywords=Cohen+computer+theory Cohen] because I have it, and it ''was'' cheap, but it's not any more.

Anyway, there are three fundamental models of computation. Each higher one is more advanced than the lower ones, in that any problem which can be solved by a lower one can be solved by a higher one, but there are some problems which can be solved by a higher one, but not by a lower one. There are various classifications, but I go by the sections in Cohen, and so have:

* Part I - [https://en.wikipedia.org/wiki/Finite-state_machine Finite State Machines] (FSM) These machines can do things like run traffic lights, washing machines, vending machines, etc. The most complicated but most common task we give an FSM is checking if a string matches a ''regular expression''. It is provable that you can construct an FSM for every regular expression which will check any string to see if it matches. The characteristic feature of an FSM is that it has a single word of memory of finite size.
* Part II - [https://en.wikipedia.org/wiki/Pushdown_automaton Pushdown Automata] (PDA) These machines are more complicated. In addition to an FSM's one word of memory, they have a stack. You can push an unlimited amount of data onto a stack, but you can only pop the stack -- you can't dig through it to find what you want, and once you pop things off, they are gone for good. We use FSMs for matching regular expressions, but they can't do things like find strings with unlimited matching parentheses. The PDA with its stack of unlimited depth is ideal for matching parentheses and such. We use PDAs for ''compilers''.
* Part III - [https://en.wikipedia.org/wiki/Turing_machine Turing Machine] (TM) These are even more complicated. Instead of a stack, they have a tape -- the machine can write a word in each cell of the tape, rewind and fast-forward to find things it wrote previously, etc. This machine is able to execute ''any'' algorithm -- the [https://en.wikipedia.org/wiki/Church%E2%80%93Turing_thesis Church-Turing thesis] defines an algorithm as something executable by a Turing machine and vice-versa. Every known algorithm can be executed by Turing Machine. It is possible that someday we will find something that everyone agrees is an algorithm, that a Turing Machine can't do, but we haven't found it yet. Turing Machines are the mathematical models for general-purpose computers.

One of the special things about part III machines is that it is possible to come up with ''one'' machine that will be able to read a part of its tape, interpret those as ''instructions'' and carry out any algorithm which can be described in those instructions. In other words, we can build a virtual computer with a Turing machine.

Turing Machines are slow, inefficient, and lacking in expressive power -- it may be ''possible'' to execute any algorithm, but that doesn't mean it's ''easy''. 

Think about our virtual machine. It doesn't have a multiply instruction at this point, but that's OK, because we can write a program to do it. There may be a fancier machine which does have a multiply instruction, but when it comes down to it, that other machine is only faster, not more powerful. Our machine without a multiply instruction ''can still multiply''.

There is a certain class of machines called ''Turing complete''. Any machine in this class can emulate any other machine. It might be faster or slower, take more or less memory, but eventually it can do it. There is no algorithm that one machine in this class can execute that another cannot. There is a formal proof for Turing completeness, but basically any machine with a writable random-access memory and the ability to conditionally execute an instruction is Turing complete. I believe our virtual machine is already Turing complete.

One point of argument - A Turing machine has an ''unlimited'' amount of memory. It is provable that there are some problems which require an unlimited amount of memory. Our virtual computer (and in fact any real computer) have a limited amount of memory. In fact, it can be argued that a real computer isn't even a Part II machine, because it can't have a stack of unlimited depth, and that therefore all real computers are Part I machines, with only one word of memory, albeit one with billions or trillions (if you count the hard disk) of bits. I say on the other hand that we can treat a real computer as a full-blown Turing machine with unlimited memory because:

* It is cleaner mathematics to talk about a machine without artificial limits
* Any program on a real computer can detect when it is about to run out of memory or hard disk and ask for more. The program can pause until the disk is changed, then continue on its way. If it needs something on the old disk, it can ask for it back.

Anyway, my point for this whole exercise is that our machine is already Turing complete, already capable of executing ''any'' program, and any further features are mere conveniences. In fact, our machine could be pared back some and still be Turing complete.

== Flags register ==


