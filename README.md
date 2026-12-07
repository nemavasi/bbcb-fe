# BlackBox Component Builder Frankenstein Edition, for JVM (bbcb-fe)

It uses https://github.com/nemavasi/bbcb-fe-compiler.

Subsystems examples: https://github.com/nemavasi/bbcb-fe-ex

<p align="center">
  <img src="screenshot001.png" alt="funny" width="800">
</p>
<p align="center">
  <img src="screenshot002.png" alt="funny" width="800">
</p>

# Why was this application created?

## Reason #1: Literate Programming

The "something-as-code" concept is currently very popular.
For instance, "Architecture-as-Code" posits that architecture should be defined in the form of code—a principle that has given rise to tools like LikeC4 and its counterparts.
Similarly, "Infrastructure as Code" (IaC) is an approach to provisioning, configuring, and maintaining servers, networks, databases, and other resources using code and configuration files, rather than through manual actions in a console or web interface.
This has become especially relevant today, as artificial intelligence—which can rapidly process any text, including such code—plays an increasingly significant role in our lives.

Meanwhile, back in the early 1980s, Donald Knuth explored the idea of ​​code as a document through what he termed "literate programming."
In this paradigm, a program is written in a natural language, with technical instructions integrated as macro-substitutions and snippets of programming code.
Here, code is not merely text; it functions as a component of a larger document—akin to a book—that includes detailed descriptions, formulas, and potentially images, charts, and more.
In essence, it is a reader-friendly work where the code is organized not to suit the requirements of a compiler, but to facilitate the reader's understanding of the underlying logic.
It is a well-known fact that code is read far more often than it is written; therefore, it should be optimized primarily for readability—though few take the extra step of transforming code into a truly literary work.
Certainly, one can refactor code—using intuitive method names, for example—to bring it as close as possible to natural language. And that is as it should be.
But we are human. For us, an image, a graph, a concise formula, or a short video or audio clip can explain the essence of what is happening much faster.
That is why I have always wanted a page containing code to be an interactive experience—one that teaches and is engaging to open.
The original BlackBox Component Builder certainly made significant strides in this direction. I wanted to go even further.

## Reason #2: WORA

The original BlackBox Component Builder was 32-bit and ran exclusively on Windows. Enthusiasts have put a tremendous amount of work into transitioning it to 64-bit, a process that is still ongoing.
I have always been drawn to the principle from the Java world: "Write once, run anywhere" (WORA). New operating systems and updates to existing ones will always emerge.
Rewriting an application every single time is, in my view, not a particularly compelling endeavor.
WORA is the cornerstone of the popularity enjoyed by Java and the JVM, especially within the financial sector. An application platform should help bridge the gaps caused by changes in hardware and operating systems.
It seemed logical to me that at least one version of the BlackBox Component Builder should operate on top of such a platform. Naturally, achieving WORA required making certain sacrifices.

## Reason #3: Limited Community Resources
Compared to the communities surrounding other popular programming languages, the number of enthusiasts for Component Pascal and the Oberon family of languages ​​is relatively small. It is simply not feasible to "rewrite the entire world"—even in the age of AI.
It is essential to foster interoperability with other programming languages. Modern Java provides access not only to its own ecosystem but also to C, C++, and any other language that compiles to the JVM.
Most importantly, it grants access to their libraries. The excellent language Clojure, for instance, also leveraged Java to avoid having to reinvent the world from scratch. This will allow the small Oberon/Component Pascal community to focus its efforts on more important tasks, while addressing other requirements by reusing existing libraries.

## Reason #4: Curiosity
It’s genuinely interesting to replace the compiler in BlackBox with Gardens Point Component Pascal (GPCP).

I hope you enjoy working with this program!
