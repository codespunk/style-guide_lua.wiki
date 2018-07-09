## When Writing Good Code Isn't Enough

Good code can be accepted as that which fulfills all of its requirements, has the shortest turnaround, and is as performant as possible. While this definition might be acceptable when describing a small library written by a single programmer, it just isn't an appropriate for projects where quality is constrained by scope, cost, and a strict schedule. Maintenance is another important cost to consider in a software's development life cycle and cannot be overlooked.

In <u>[Frequently Forgotten
Fundamental Facts about
Software Engineering](https://pdfs.semanticscholar.org/7eee/629b22cd3db63296cac13a0c37cb0a7235f6.pdf)</u> by Robert L. Glass talks about how maintenance typically consumes 40-80% (60% average) of software costs and that the time spent during this activity is dominated by the additional task of "understanding the existing product." The conclusion made by Glass that maintenance is more difficult than development.

If so much of the cost of software is maintenance, of which the dominant time expenditure is reading and understanding, it can be concluded that any improvement which can be made to productivity to reduce the amount of time required to understand a piece of code, would have a significant impact at increasing its value to the project as whole.

## The Importance of a Standard

It's not unusual to see an author reach for a style guide when writing a novel, perhaps even the venerable <u>[Chicago Manual of Style](http://www.chicagomanualofstyle.org)</u>, originally published in 1906. Words as they are written an presented have a significant impact on reader and how well a particular thought or emotion can be shared.

Accepting that programming is itself a form of communication, even a _language_ unto itself, it should be no surprise then that there are similar guides to for software architects whose final blueprint is the source code they write.

Standards arose from the need to collaborate with others in a way that was consistent for its readers and to alleviate the burden of translation. This would provide some assurance that those familiar with the standard would could not only read but understand the author's intent.

A style guide for software is then no different from any other standard. It's meant to be used as blinders for the author so that they can focus on the content and to provide relief for the reader by providing a consistent presentation.

## The Goal of this Style Guide

The goal of this style guide is to make writing code in Lua easier to write for those coming from strictly typed languages and easier to read for anyone trying to maintain the code later.

As a programmer who is experienced in C++ and Java, I admire Lua's simplicity, ease of implementation, and simple structure. If you are already familiar with other languages then it is very easy to pickup Lua and immediately start producing results without any boilerplate code or the need for a large IDE for analysis and introspection. But all of this simplicity comes at a cost.

As simple can be to write code in Lua, many of the features which make it as approachable as it is are also responsible for making it hard to read. This is primarily due to its lack of strictly defined types, nil values, shared keywords, multiple return values, sparse arrays, second-class objects, tables as the only container, and a small standard library. I could continue on like this for some time but I feel that this short list provides a sufficient impact.

Lua serves its purpose and I recognize that. It is a tiny language that is easy to extend and implement as a scripting language in any environment. You don't _need_ to use a style guide to get things done. But if you plan on maintaining your work or collaborating on it with others, then following any style guide, be it this one or another, is encouraged.

Each individual often has their own personal workflow through which they are most productive. There is an immediate barrier for entry when the first requirement to get anything done is to load up an Integrated Development Environment (IDE), or worse, a specific IDE. While a sophisticated environment is a useful tool for productivity, I believe that code should accessible to anyone using a text editor and able to be introspected naturally with minimal effort. You will see that of the choices I make for style will reflect this.
