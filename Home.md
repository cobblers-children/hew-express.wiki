# hew-express
Let's build Enterprise-ready Hello World apps in NodeJS.

## Background

Most frameworks are configured for ease of developer onboarding. They have permissive defaults. Getting from there to production-ready takes a lot of work, and reading a lot of docs, which also tend to change from major version to major version.

At first, your web servers will log (ambiguously) to console. They won't collect any stats, they can't handle restarts. They don't in fact have any of a number of mission-critical concerns turned on, or in some cases even installed. And sometimes we miss one entirely, resulting in big problems and hard questions. 

My development world has been moving to smaller and smaller applications. Probably yours has too. So now we aren't setting this up once per team, or even per project. We're setting these up a couple times a year, and with each one there's a bigger expectation that we get it right the first time.

A while back, I saw a [video from Kenny Bastani](https://www.youtube.com/watch?v=0C7J7hFv_pk) in which he described himself:

    "I make highly scalable Hello World Apps for a Living"
    
And I said to nobody in particular, *"That's what I want to do!"*

## Why not just use a project template generator?

Generators almost never have a 'migration mode' to take an existing project and upgrade it to the new version.  The last independent project I worked on, I ended up spending an hour or two every time I had a chance to sit down with it just upgrading Ember, generating a new project with it, diffing it against my code, and figuring out how to make the same changes. Only then could I go about fixing regressions, backward-incompatible changes. This was a serious damper on my motivation.

A generator doesn't know how to modify an existing project.  It only knows how to make a blank one.  So you make an old project, a new project, see what changed, and then add that code to your project, fix bugs, and commit.  Every upgrade is a three-way merge done by hand.

## So what's the alternative?

Instead of running a generator, you fork a git repository, containing everything you might typically find in a 24/7 application, except for the application.  As the modules accumulate breaking changes (say, express@3.0 to express@4.0), you pull commits from the upstream and merge them in.  

## How can I help?

It's been a while since I've worked on a green-field application, but I have a bunch of plans on the drawing board. I would love any ideas, code or critiques you can offer, or some partnership on these modules.
