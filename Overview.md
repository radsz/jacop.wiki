JaCoP

JaCoP solver is Java-based open source solver developed and maintained mainly by two people 
Krzysztof Kuchcinski - Dept. of Computer Science, Lund University, Sweden, 
and Radoslaw Szymanek - migrosonline.ch, Switzerland.
 
Moreover a number of students have contributed to the solver by programming first versions 
of different global constraints and set constraints. The solver is being used in academia 
for research and teaching as well as in industry for commercial purposes. The most successful 
use of the solver is within Electronic Design Automation community, since both main authors 
come from that community.

JaCoP supports finite domains of integers and sets of integers as well as floating-point domain.  
It offers a significant number of primitive and global constraints on these variables to 
facilitate modeling as well as modular design of search. This allows to tailor search to
characteristics of the problem being addressed. It has currently more than 100,000 lines of code, 
not including examples and testing code. The examples which are the preferred way to document the 
abilities of JaCoP have more than 20.000 lines of code. The core developers have been working on 
JaCoP since 2001 during their free time as a hobby activity. It has been refactored, transformed, 
and improved many times. Initial versions of JaCoP were even 3 orders of magnitude slower than 
the current version. JaCoP implementation has been influenced heavily by more than 20 research 
articles. Moreover, JaCoP was used as a tool to conduct experiments for CP publications.

The major focus of JaCoP are its constraints. These constraints include rich set of primitive, 
logical, and conditional constraints as well as many global constraints. The most important 
global constraints are as follows :

- diff2, 
- cumulative, 
- alldifferent (with bounds consistency and GAC algorithm based on Régin's algorithm),
- gcc, 
- extensional support (with three different state-of-the-art approaches)
  and extensional conflict,
- among,
- element, 
- circuit and subcircuit,
- knapsack, 
- binpacking,
- regular,
- netflow, and 
- geost.

JaCoP software has won many awards in the international Minizinc competition over number of years. 

JaCoP solver can be used directly from Java but it has several front-ends. It has FlatZinc language 
interface that makes it possible to execute MiniZinc models. Therefore, you do not have to program 
in Java in order to use this solver. It is enough to learn Minizinc, automatically transform it into 
optimized Flatzinc and read the problem into JaCoP. 

For software developers that love Scala, we also provide Scala based domain-specific language so 
it is easier to create your own constraint programs even in more intuitive manner. 

JaCoP is a Java Constraint Programming solver. It provides a significant number of (global) constraints to facilitate efficient modeling. It also provides modular design of search to help user tailor search to specific characteristics of problem being addressed. It is currently more than 100.000 lines of code, not including examples and testing code. We have been working on JaCoP since 2001. It has been refactored, transformed, improved many times. JaCoP provides a large library of examples as well as extensive Java API documentation. There are more than 20.000 lines of code explaining how to model and solve diverse problems. We have cases of JaCoP usage by young people at high school age. CP technology is not easy to use so at least we tried to make using JaCoP as easy as we could. JaCoP is being used in research, teaching, and industry. We participated in Minizinc Challenge and our solver has been awarded many times silver prize in a fixed category. Our users give us [very good recommendations on SourceForge](http://sourceforge.net/projects/jacop-solver/reviews/) as well as [Github stars](https://github.com/radsz/jacop/stargazers).

If you are a researcher, you will find that JaCoP is an easy to use tool, easy to extend to fit your particular needs, as well as quite efficient in solving large problems. JaCoP has been used for research which only applies CP technology as well as for research within CP field itself. We have implemented techniques and research from more than 20 research articles. If you are software engineer writing a software you will find that JaCoP as any CP solver provides you with the ability to model the problem at hand as well as evaluate number of different search approaches to find an efficient one. Use the wealth of knowledge encoded within constraints to increase the reasoning/solving power of your software solution.There are number of people who may act as consultants to help you apply CP technology in the form of JaCoP inside your project.

There are quite many other constraint tools which have been implemented since the inception of JaCoP. Every system is different as they trade extendability, functionality, ease of development for efficiency in a different way. There are tools which sacrifice everything for efficiency, other tools which choose C++ over Java to avoid costs associated with executing Java programs. Our own experiments and the results of Minizinc Challenge competition indicate that JaCoP is a very good Java solver, it may be even faster than good C++ based solver due to rich library of global constraints. If you are looking for easy to use, easy to maintain, easy to extend and efficient solver written in Java then JaCoP is a must try for you.
