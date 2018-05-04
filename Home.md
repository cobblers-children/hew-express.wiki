# hew-express
Let's build Enterprise-ready Hello World apps in NodeJS.

## Background

As my development world has been moving to smaller and smaller applications, I've lamented how few frameworks come fully set up out of the box, and wished aloud for somebody to try something new.  From busy work to dangerously insecure defaults, this situation has troubled me for a long time and I've brought it up to colleagues more than a few times lately. 

Recently I saw a [video from Kenny Bastani](https://www.youtube.com/watch?v=0C7J7hFv_pk) in which he described himself:

    "I make highly scalable Hello World Apps for a Living"
    
And I said to nobody in particular, *"That's what I want to do!"*

## Why not just use a project template generator?

Because the last two times I used a template generator they let me down as soon as the next version of my framework came out.

Okay, story time.  So a couple years ago I took a little time off after a contract.  In addition to a much needed vacation, I planned to work on some project management tools for my favorite hobby (something some people do for a living).  

I picked Ember, which has a project generator.  But I was spending two days every two weeks on my project, and my work time quickly started to look like this:  Spend one day upgrading Ember, and one day adding features.  

A generator doesn't know how to modify an existing project.  It only knows how to make a blank one.  So you make an old project, a new project, see what changed, and then add that code to your project, fix bugs, and commit.  Every upgrade is a three-way merge done by hand.

## So what's the alternative?

Instead of running a generator, you fork a git repository, containing everything you might typically find in a 24/7 application, except for the application.  As the modules accumulate breaking changes (say, express@3.0 to express@4.0), you pull commits from the upstream and merge them in.  

## How can I help?

It's been a while since I've worked on a green-field application, but I have a bunch of plans on the drawing board. I would love any ideas, code or critiques you can offer, or some partnership on these modules.
