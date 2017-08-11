# Development Guide

## Features, Bug Reports and Improvements

Work should be categorised according to the type of work they entail.

### Features

These can be a single task that describes an addition of change in functionality or a group of related tasks grouped together as part of a feature story.

Features should be created and described up front. Prioritisation should come from the negotiation between the various departments and interests in the company.

Technical details and notes should be added and will be used by developers to assess the time a feature might take to implement.

### Bugs

These are considered urgent bits of work and should normally take priority and overriding the current work schedule. Anything that adversely  affects the usability of the product and customers ability to perform essential functions should be considered a bug.

### Improvements

An improvement can be thought of as any bit of work that is non-essential and doesn't affect the overall functionality of the product. It may typically involve re-factoring or changing an underlying library or technology.

They may contain work that hopes to remove barriers from future development or improve the code base in terms of performance or understandability.

They should be assessed in terms of how much they are slowing down daily work or even how much they effect developer morale.

### Branch naming

For clarity branch names should be prefixed with the type of work they entail, ie.

	feature/task-name
	bugfix/task-name
	improvement/task-name

When you've finished with a branch and all the changes have been merged into staging. Delete it. If you see a fully merged branch but aren't the owner. You should also feel free to delete it.

## Adding a feature

1. Agree on the user story with the team
2. Create a branch in git for this work, it should be branched off from **master**
3. With the user story as a guideline, create a functional test which exercises the happy path through this user story. At this stage you may want to add any edge cases you can think of as comments in this test for later fleshing out
4. Now start adding code. Only write code that progresses the functional test. Do not write speculative code that you think you will need later. Just focus on progressing the functional test.
5. Write unit (aka *fast*) tests for this code. It's up to you whether you write the code or the tests first. But if you write them afterwards make sure you see them fail in the expected fashion at least once.
6. The functional test is now passing! Great. At this point decide whether the feature is finished, or whether the functional test needs to be extended because it doesn't capture all the edge cases or requirements of the feature. If it does need to be extended then do that, and go back to step 4 to continue the process
7. If the functional test is now passing, all edge cases have been considered, and the feature seems complete then do a final **rebase** against master and create a pull request (also against master) for your feature branch to be merged. This will trigger the process of code review with the rest of the team.  
8. Once merged into master your feature will now trigger an integration build. If this build fails you will need to fix the problems and generate a new pull request
9. If the build passes your code will be be deployed automatically. Congrats! 

## Keeping your feature branch up to date with master

Regularly, daily at the least, rebase your branch against current master. This way your branch will always be up to date and you can deal with merge problems in a timely fashion. 

## Basic principles

### [DRY (Don't Repeat Yourself)](https://en.wikipedia.org/wiki/Don't_repeat_yourself)

The fewer lines of code in the code base the better. Smaller code bases are easier to understand. Easier to change, and easier to reason about. If you see two pages of code where each line looks kind of identical you have to read the entire two pages to check that. Those two pages could be condensed into two lines and you would see immediately.  

If there are repeating blocks of code they should be refactored into functions. If you have a long list of calls to a function where just the argument changes put those arguments into a list and loop over them. Look at the code base and try and figure out how you might shrink it. How you might DRY it out. Code bases tend to grow over time. But mostly they don't have to.  

### [The Rule of Three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming))

This rule may seem to contradict the principle of DRY. But it doesn't really. It just softens it and makes your work less frustrating. This principle is simple. Wait until you see a pattern occur three times before you try and generalise it. So copy that hunk of code once. But if you find yourself doing it for a third time then now would be a good time to refactor it out into a function. Some kind of reusable abstraction that makes our code easier to read and work with. This rule helps you avoid wasting time thinking too much about a simple bit of code that will never be reused. It's simple! Great! No need to create any abstraction around it. Wait until you know it's going to be used repeatedly and then make it beautiful. 

### Leave things better than you found them

When you make a change to the code base you should always leave it slightly better than you found it. If you're touching a class, or modifying a function, take some time to refactor it. Add or update the comment. Remove an unused import. Restructure a conditional so that it's not a double negative. 

And NEVER ever make a mess. Everyone making small improvements can pull a code base back from the edge. 

### Use descriptive names

Whenever you're writing, reviewing, or refactoring code. Ask yourself. What does this variable represent? What can I call it that makes it easier for future readers to understand what it is? This is key to readability. 

Create additional variables or functions where things are confusing, this can give great clarity to code. Instead of 

    if ((condition_x and condition_y) or not condition_z)
        do ring_bell()

You might write:

    door_can_be_opened = ((condition_x and condition_y) or not condition_z)

    if door_can_be_opened
       do ring_bell()

## Educational Resources
* [Why Unit Testing?](http://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/)
* [Why use pull requests?](http://blog.doismellburning.co.uk/2015/05/29/some-things-id-like-you-to-do-when-writing-software/)
* [You Are not Going to Need It](http://martinfowler.com/bliki/Yagni.html)
* [The Principles of Good Programming](http://www.artima.com/weblogs/viewpost.jsp?thread=331531)
* [Self Testing Code](http://martinfowler.com/bliki/SelfTestingCode.html)

## Style

As simple as possible but no simpler.

## Comments

Comments should be kept to a minimum. If the purpose of a bit of code is so obtuse that you feel it should be heavily commented. Perhaps try writing better variable names. Or break discrete actions into named functions that clearly communicate what they are doing. 

Good comments explain an exceptional circumstance. The **reason** behind a necessary hack that would otherwise confuse the reader. 

    # Workaround for floating point bug in <foo> package, 
    # see issue on github here: https://....

    // If we don't hold a global reference here 
    // the object gets garbage collected which breaks xyz

Bad comments re-explain perfectly readable code and are full of lies. The lies aren't usually intentional. But once a piece of code has been updated three times without the comment being changed then  you can be sure they'll exist. 

    start = time.time()
    while start + 20 < time.time() :
        # loops until 10 seconds have passed 

    // wibble is an instance of our comms object 
    var wibble = new EggBeater() 

Bad comments confuse programmers by making them doubt the intentions of a piece of code. 

The **real** comments on a piece of code's expected behaviour can be found in the unit tests. These are always up to date and truthful. Because otherwise they simply won't work. Comments on the expected behaviour of the entire system can be found in the functional tests. 

### Documentation

Comments should not be confused with documentation. All external facing APIs need documentation. Python has the ability to extract doc strings and use them so perhaps we should do that. 

### Python 

We use PEP8. Install it and run it. 

Variables, functions, and method names are all `under_scored`, only `CONSTANTS` and `ClassNames` contain capitalization. 

The standard quote mark is the `"`. So prefer it, and only use `'` when required to by the contents of the internal string. 

### JavaScript

It's recommended to use the default style guide recommended by jsHint.

### Angular

Some interesting, perhaps controversial notes here: https://medium.com/@bluepnume/sane-scalable-angular-apps-are-tricky-but-not-impossible-lessons-learned-from-paypal-checkout-c5320558d4ef#.4n5c26gqb

### Regular Expressions

https://blog.codinghorror.com/regular-expressions-now-you-have-two-problems/

### Golang

Gofmt is pretty much all we need here

Maybe incorporate this presentation. Lots of really nice points here: 

http://www.slideshare.net/pirhilton/how-to-name-things-the-hardest-problem-in-programming