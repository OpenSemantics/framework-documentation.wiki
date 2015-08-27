# Crazy Talk Ahead

Why are you reading this? No gems or insight is to be found here. Just
ramblings of some crackpot...

The intent of this repo will more than likely diverge from the content of this
repo. My current intent is to openly document my research as it relates to
application frameworks. They're puzzles to me, each one expressing different
combinations of semantics than some other set of frameworks, regardless of
the language. Even more fun is teasing out vulnerabilities by (ab)using these
semantics.

When I was at Coverity, now [Synopsys](http://www.synopsys.com/home.aspx), I
researched many different Java web application frameworks. I learned how both
control and data flowed through them. As one who harbors some curator gene,
I enjoyed these classifications. Synopsys in turn enjoyed this IP, making its
product just a bit better than it was before.

In 2013 [Dinis Cruz](https://twitter.com/DinisCruz) approached the
Coverity booth at [AppSec USA](http://2013.appsecusa.org/) in NYC. I happen to
be a booth babe during his stop. Dinis made a plea that Coverity open up its
framework IP to everyone. He went on to discuss how we're going to make the
same mistake as... I dunno. Because I was already not listening to him and
smugly thought, well, that's silly. Why would Coverity want to open source
their understanding of
[Spring](https://en.wikipedia.org/wiki/Spring_Framework) and whatever other
frameworks at the time? Our understand is the best understanding!
Our shit rocks! It's a competitive advantage I naively thought.

# But It Isn't

In practice no one gets everything right about all frameworks. Static 
analysis vendors each have varying coverage when it comes to framework
knowledge. And this isn't me throwing shit on on my previous employer like
I'm some chimp. No... No, I'm throwing shit at the industry in general.

Something annoying about the current state of our industry is that the only
way to objectively test a vendor's understanding of a framework is by... fuck
if I know. Even the most well-written benchmark will have false negatives
that miss testing something that ought to be tested. Additionally, I've
never seen one convey what portion of the framework is actually being used in
practice, which is essential when a vendor has to prioritize features.

# Change Is Needed

I think the static analysis vendors need to solve better problems. Be that
data flow engines, call graph creation, type resolution, etc., just do smart
things with your time. You're staffed with fucking PhDs for Christ sakes.
Why are you documenting what someone else probably already documented,
somewhere else?

So my contribution to this great world of ours is to do the above openly.
It benefits me, don't get me wrong. I consult now, helping others understand
defects in code they manage or their developers write. And if you want to 
pay me to do this stuff, by all means! My only requirement is that 
whatever knowledge I gain from public off the shelf frameworks, APIs, etc., is also
made public. I'm releasing everything under the
[Apache License 2.0](https://en.wikipedia.org/wiki/Apache_License). It's a
little less permissive than a BSD license but not as crazy as a GPL license, 
in my IANAL world. If you push to this repo, you also agree to license your
code using an Apache License 2.0 version, blah blah blah.

Long term, I hope static analysis vendors can agree to pool their efforts
when the problem reduces to mundane human O(N) tasks like documenting
frameworks. This repo doesn't need to be it. Just that *some* repo out
there is. This repo is just my little slice of GitHub pie, nothing more and
nothing less.

# Seriously?

You read all of this? Get back to work!
