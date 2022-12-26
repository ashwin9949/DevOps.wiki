Welcome to the DevOps wiki!
Python :

**What is a programming language?**
* Programming is simply a way for us to give instructions to computers. We give it an instruction manual and the computer follows.

* I can't just tell my computer what to do.You see, computers don't understand English or any other human language, for that matter. So what language do computers speak?Well, they speak in ones and zeros.

* All electronics speak that language of on or off zero or one.But writing ones and zeros would be gibberish for us. It's hard for us to communicate like that, right?

So humans have developed programming languages that are in between human language and machine language. That is zeros and one. Some programming languages are lower level than others. That is their closer to machine language and other programming languages are higher level than others. That is their closer to English or a human language. And there are lots of programming languages.

You have languages like assembly that is really, really close to machine code.
You have languages like Python and JavaScript that are really, really close to English.

We have these programming languages that we usually write on a file such as Python, JavaScript,maybe even Java.And then we somehow need to get these files that we write into ones and zero so that the our machines can understand.Well, we need a translator, right?

* We take our code that we write what we call a source code written in a programming languages, and we give that to a translator that can understand that language but also understands machine language.And this translator just translates these files for us.So what is this translator?

* Well, it's another program written by a human.It can either be an interpreter or a compiler.

Now. Python usually uses an interpreter. And an **interpreter**, just like a translator, _**goes line by line through our code and executes our code on our machine**_.

Compilers are a little bit different. They take your code all at once, reads the entire file all at once, and then translates that to machine code.

So again, **_interpreter goes line by line and each line executes an instruction.A compiler takes the entire file and turns it into machine code_**.when we write code, whether it's Python, JavaScript,Java C or C++.What we're doing is we're typing it in a language that is human readable.We're giving it to one of these translators, like an interpreter or a compiler, and these spit outcode that are able to run on our machines.

So to review interpreters, translate line by line and execute the line before going to the next line.

_**Compilers translate all lines of a program to a file, usually called a binary, and execute the whole file at once.**_

![image](https://user-images.githubusercontent.com/51076815/209578704-0baa56a8-5cd3-4e08-b166-1b33fde601d8.png)




![image](https://user-images.githubusercontent.com/51076815/209579010-db8413ce-b7e8-41ef-9e39-3db47e4e105e.png)
Transcript
Welcome back.

We just learned what a programming language is.

It's just a set of instructions that we give to a translator. And this translator can be an interpreter or a compiler. And we give these files that we create our own code, our source code to these translators. And they allow us to give instructions to machines, to computers, to phones.

So we learned that we need these machines in order for us to write Python.Well, we download them and here we download Python from the Python Software Foundation from python.org.

They tell the machine what to do. However, different languages have different ways of doing it. this idea of downloading this translator. The thing is, when people refer to Python the language, they're most likely talking about the implementation.
That is, they're talking not about the language itself because Python the language is just a specification.

You can think of it as a document that somebody wrote that says, Hey, when I write the words def,that means something in Python.And when I write something like print, that means something in Python.But the translation machines, well, we can have tons of them.Different interpreters, different compilers.For example, python.org.

When you click download here, you're actually downloading this the C python because it's written inthe C programming language. This is what you're downloading. It's a program written c.To read your python file and well, run it on a machine.

But there's other implementations. For example, there's the Python project and this is a translator that is written in the Java language.
There's Pi Pi, which is actually written in Python.So it's a interpreter.It's a translation machine written in Python.And then there's also things like iron and Python, which is written for the dot net framework.

So here's a little trick question. When you download from Python, the official language is actually C Python. You're downloading this interpreter that follows the Python specification.But at the end of the day, it's a machine built by somebody. But these machines can well come in many forms.So when most people talk about Python, they're talking about this one C Python that well does our translation for us.

It interprets our python code and runs it on our machine. So we're downloading this.And if you want to really get into details as to what we're downloading, what we're downloading, a machine that takes our python code, And it goes through the interpreter which we download using C python.And this C python is going to create something called a byte code.

For example, this byte code prints hello world on our screen.Now, 

By code, this looks pretty well confusing.Just for printing.
Hello.World to the screen.

Well, the interpreter does that automatically for us.We see we don't see it.It's behind the scene.

Now, once it creates a bytecode that is closer to machine code, it then uses the C Python virtual machine.Again, just something that runs this code and then this code gets run on our machine.


_**We're writing Python .It goes gets interpreted line by line and formed into what we call byte code. And this bytecode gets run on the C Python virtual machine, which runs on our computers, our phones, our laptops. And when we're downloading from Python dot org, we're downloading these two pieces so that once we have them downloaded, we can run Python.**_
