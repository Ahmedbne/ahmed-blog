+++
date = '2026-10-06T19:29:00+01:00'
draft = false
title = 'The Market That Watches Itself: Reflexivity, Expectations and Financial Instability'
math = true
showtoc = false
+++

I'd like you to pick a number between 0 and 100. I'm going to ask the same thing of everyone who reads this, and the winner's whoever comes closest to two thirds of the average of all the answers. Go on, take a moment. I'll wait. I've got a cup of tea.

So what did you do? Let me guess, because you're not as mysterious as you think and neither am I. You thought, well, people will say anything, so the average will be about 50, and two thirds of it is 33. And then, if you're that sort of person, you thought, hang on, everybody else will have thought of that. So they'll all say 33, so I should say 22. And then you caught yourself. They'll all have thought of *that*. So it's 15. Then 10. And there's a kind of vertigo, isn't there, you feel the floor going, because there's no reason to stop, and you slide all the way down until you're at zero. Zero's the only answer where, if everybody gives it, nobody wishes they'd said something else.

And if you say zero you lose. Every single time! When Rosemarie Nagel did this with real people in the nineties the average was somewhere in the thirties, and it's been done since in newspapers, with thousands of readers, and the winning number tends to be something like 13 or 17. The people who proved the theorem lose to the people who thought about the others who hadn't. You have to be exactly one step cleverer than the crowd, and two steps is as bad as none.

It's Keynes's beauty contest. In 1936 he said that professional investment's like those newspaper competitions where you've got to pick the six prettiest faces from a hundred photographs, and the prize goes to whoever's choice is nearest to the average of everyone's choices. So you don't choose the ones that you find prettiest, nor even the ones you think the average opinion will think prettiest. *We have reached the third degree*, he says, where we devote our intelligences to anticipating what average opinion expects the average opinion to be. He'd made and lost and remade a fortune himself, by the way, he knew what he was talking about, he used to do it in bed in the morning.

What I want to understand is what sort of thing a market is, if it's like that. Because a thermometer doesn't care what you think of the temperature. You can have whatever opinion you please about Jupiter and it goes round regardless. But a price is *made* of opinions about the price. It's a thermometer that gets warmer if enough people look at it and say, gosh, it's getting warm. And I'd like to know if such an object can ever sit still, and the question that really gets under my skin is this one, whether it might be unstable not because people are fools, we all know that song, but precisely because they're being rational.

I ought to begin with the case for the defence, it's a very strong case and it's beautiful, and most of the people who sneer at it have never seen it. In 1965 Paul Samuelson published a paper with one of those titles that does all the work, *Proof That Properly Anticipated Prices Fluctuate Randomly*. Suppose some asset will be worth $V$ at the end. Nobody knows $V$. At time $t$ everybody knows the same things, call it $\mathcal{F}\_t$, and that grows, people learn, nobody forgets. And suppose that the price is simply the best guess,

$$P_t = \mathbb{E}[V \mid \mathcal{F}\_t] .$$

Then what's the best guess of tomorrow's price?

$$\mathbb{E}[P\_{t+1} \mid \mathcal{F}\_t] = \mathbb{E}\left[ \mathbb{E}[V \mid \mathcal{F}\_{t+1}] \mid \mathcal{F}\_t \right] = \mathbb{E}[V \mid \mathcal{F}\_t] = P_t .$$

It's today's. The best guess of what you'll think tomorrow is what you think now, because if you knew that you'd change your mind in a given direction you'd have changed it already. $\blacksquare$ So the changes can't be predicted. And see what that does to common sense! Prices jitter about like a drunk, and people say look, it's madness, it's a casino, and Samuelson says no, no, that's what it looks like when everyone's being perfectly sensible. Order would be the sign of stupidity. If you could see a pattern it'd mean that somebody's asleep. Eugene Fama made it into a programme in 1970, the efficient market hypothesis, a price that fully reflects all the information there is, and he tested it, and it's astonishing how hard it is to beat, most people who're paid to do it don't.

(And it's a martingale again. If you've read what I wrote [about arbitrage](/math/noarbitrage/) you know they turn up everywhere, like cousins.)

So there's the serene picture. The truth's out there, somewhere, $V$, the fundamental value, and the price is a lamp that points at it and shakes a little. The arrow goes from the world to the price.

And now George Soros stands up at the back. He'd wanted to be a philosopher, he'd sat at Karl Popper's feet at the London School of Economics, he'd sent him essays, and then he went off and made an unreasonable amount of money, and I think he'd have given back a good part of it to be taken seriously by the philosophers. And he says the arrow goes both ways. He says people in a market have got two things going on at once. They're trying to understand the situation, so the world shapes what they think, and they're acting on what they think, which shapes the world. And if these two run at the same time, then neither's got a fixed thing to hold on to,

$$\text{thoughts} = \varphi(\text{world}) , \qquad \text{world} = \psi(\text{thoughts}) .$$

Economists were unimpressed and said, quite correctly, that what you've got there is a pair of simultaneous equations, we've been solving those since the eighteen-seventies. You substitute, and find the fixed point, world equals $\psi(\varphi(\text{world}))$, and there you are.

And it's true! Let me do it for them, because they deserve a fair hearing. John Muth, 1961. Let's say the actual price depends upon the price that people expect, $p = f(p^e)$. If farmers expect a high price they plant a lot, and then there's a glut and the price is low, so here $f$ goes down. What should you expect? Expect the thing that'll turn out to be true if you expect it. A rational expectation's a number $p^\*$ with

$$p^\* = f(p^\*) ,$$

and if $f$ is continuous and takes an interval into itself there always is one, that's the baby version of Brouwer's theorem and you can draw it. Look at $f(p) - p$, it's not negative at the left end, it's not positive at the right end, so somewhere in between it's zero. Public prediction's possible, then. You can announce a forecast that takes into account the effect of announcing it. It's such a pretty argument. It means that self-reference in itself isn't fatal, the snake may bite its tail and be quite comfortable.

But does it *get* there? Nobody asks. I mean there's a fixed point all right, as there's a point where a pencil stands on its tip. Suppose the farmers aren't oracles, they're farmers, and they expect next year's price to be like this year's. Then $p\_{t+1} = f(p_t)$. Near the fixed point write $p_t = p^\* + x_t$ with $x_t$ small, and

$$x\_{t+1} \approx f^{\prime}(p^\*) x_t , \qquad \text{so} \qquad x_t \approx \left( f^{\prime}(p^\*) \right)^t x_0 .$$

If $|f^{\prime}(p^\*)| \lt  1$ the errors shrink, and the market finds its way home like a cat. If $|f^{\prime}(p^\*)| \gt  1$ they grow. Too much one year, too little the next, then far too much, and it swings about wider and wider, that's the old hog cycle, economists in the thirties drew it and it looked like a cobweb. And it's the same fixed point, the same equation, the same perfectly rational equilibrium sitting there in the middle, in both cases! The equation $p^\* = f(p^\*)$ can't tell you which. Existence is one question and stability's another and they've got nothing to do with each other, and I'd say a good half of the quarrel between Soros and the economists is two parties answering those two questions at each other, loudly, for forty years.

So what makes the slope large? That's where the reflexivity comes in, that's the bit we can measure. Let me take the simplest feedback there is. Something happens in the world, a bit of bad news, and the price falls by $\varepsilon$. And suppose for each euro by which the price falls, some people have got to sell, and their selling pushes the price down by a further $\beta$. Then that fall makes others sell. In total

$$\Delta P = \varepsilon + \beta \varepsilon + \beta^2 \varepsilon + \cdots = \frac{\varepsilon}{1 - \beta} .$$

A geometric series, you met it at school, you were probably bored. With $\beta = 0.5$ the market moves twice as much as the news. With $\beta = 0.9$, ten times. With $0.99$, a hundred times, the same little piece of news. And at $\beta = 1$ there's no answer, the sum's infinite, the slightest cough brings the house down. Now here's the thing that I want you to see, there's nothing dramatic about $\beta$ on the way. It goes from $0.90$ to $0.95$ and nobody feels it. It's a quiet year. It's all in the denominator.

And who're these people who have got to sell? Surely they're the fools, the panickers? Well, no. It's October 1987, and they're the prudent ones. There'd been an invention, portfolio insurance, by two excellent academics from Berkeley, and it's straight out of option theory, you want to protect your pension fund against a fall, so you manufacture a put option yourself, by trading, you hold fewer shares as the price goes down. It's the recipe, the soya lobster, I've cooked it for you before. It's correct. It's mathematically *correct*, for one person. And some sixty to ninety billion dollars were following that recipe, and on the Monday the prices fell, and the recipe said sell, and they all sold, so the prices fell, so the recipe said sell. The Dow lost twenty-two point six percent in one day. There wasn't any news! People have been searching for that news for nearly forty years. Each of them was doing something rational and they'd all assumed the same thing, that the market was somebody else.

I think that's the sentence. They'd all assumed that the market was somebody else.

And it isn't just that week. David Cutler, James Poterba and Larry Summers in 1989 took the fifty biggest days of the American stock market since the war and looked at the newspapers of the next morning to see what had happened. And for an awful lot of them, nothing had. The papers were reduced to saying that the market fell on fears of a fall. And Robert Shiller had seen it some years before with a lovely small argument, I can do it for you here. If $P = \mathbb{E}[V \mid \mathcal{F}]$ is the best guess of $V$, then the error $V - P$ is uncorrelated with the guess, because if it weren't you could improve the guess. So

$$\mathrm{Var}(V) = \mathrm{Var}(P) + \mathrm{Var}(V - P) \ \ge \ \mathrm{Var}(P) .$$

A forecast's got to be *calmer* than the thing it forecasts. It must be, it knows less, so it commits itself less, a good weather forecast varies less than the weather. $\blacksquare$ And then Shiller took a century of dividends and calculated what shares would've been worth to someone who knew the future, and compared it to the prices, and the prices jumped around several times *more* than the truth. The shadow was dancing while the man stood still. There've been arguments about the statistics ever since, about trends, about whether the discount rates move, serious ones, and he shared the Nobel prize in 2013 with, I do love committees, Eugene Fama.

More recently people have tried to weigh the reflexivity directly. Think of price changes as if they were earthquakes, each one may come from outside, or may be an aftershock, a child of some previous one. If each event has on average $n$ children, then one event from outside makes a family of

$$1 + n + n^2 + \cdots = \frac{1}{1-n} ,$$

look who it is, and the proportion of events which are somebody's children, which the market did to itself, is $n$ exactly. Vladimir Filimonov and Didier Sornette estimated it in 2012 for futures on the S&P 500, and they found that it had climbed over the years to something like $0.7$ and more. And then Jean-Philippe Bouchaud with Stephen Hardiman and Nicolas Bercot said no, if you do it with more care over the long memory, it's been near to 1 all along. *Near to one!* They're still discussing it, and the estimate's delicate, how you count matters a great deal. But nobody in that argument's saying it is small. On any reading, most of what moves the price is the price.

So let me build a toy, I can't think without one. Let $x_t$ be how far the price is from its sensible value, in some convenient units, positive for too dear and negative for too cheap. There're two sorts of people in my market. There are those who follow the trend, if it's dear they think it's getting dearer, they push $x$ further out, multiply it by some number $a$. And there are those who know the value, and they push back, gently when the price is nearly right, because then it's hardly worth getting out of bed, and fiercely when it's absurd. The simplest formula which does this is

$$x\_{t+1} = a x_t - x_t^3 .$$

And that's all, it's one line, there's no noise in it, no news, no stupidity, no dice. I've only got one knob, $a$, how strongly the crowd believes in itself. Let's turn it.

When $a \lt  1$, $x$ goes to zero. The price finds the value. Fama's happy. At $a = 1$ the value stops being stable, and it's not that it's disappeared! Zero's still a solution, it's still an equilibrium, it's still the only price which is right. It's the pencil on its tip. And two new resting places open up, where $x = a x - x^3$ which gives

$$x = \pm \sqrt{a - 1} ,$$

too high or too low, and the market settles in one of them, and which one, well, that depends on which way somebody sneezed. A stable, peaceful, permanent mispricing, and everyone in it sees the price confirm them every morning. Is *it* stable? The slope there is $a - 3x^2 = a - 3(a-1) = 3 - 2a$, and that's between $-1$ and $1$ as long as $1 \lt  a \lt  2$. So at $a = 2$ these break as well. Now the price jumps back and forth between two values. Then you turn the knob slightly and it's four values, then eight, then sixteen, the doublings come faster and faster, and at about $2.3$ the whole thing gives way and there's no pattern left, ever, it never repeats.

{{< rawhtml >}}
<figure style="margin:2.5rem 0;">
<svg viewBox="0 0 720 425" role="img" aria-label="Bifurcation diagram of the cubic map: one resting price, then two, then repeated doublings, then chaos." style="width:100%;height:auto;display:block;font-family:'Crimson Pro',Georgia,serif;">
<image href="/images/bifurcation.png" x="40" y="20" width="660" height="358" preserveAspectRatio="none"/>
<line x1="40.0" y1="378.0" x2="700.0" y2="378.0" stroke="#444" stroke-width="1.5" />
<line x1="150.0" y1="375.0" x2="150.0" y2="381.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="150.0" y="399.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >1</text>
<line x1="287.5" y1="375.0" x2="287.5" y2="381.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="287.5" y="399.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >1.5</text>
<line x1="425.0" y1="375.0" x2="425.0" y2="381.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="425.0" y="399.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >2</text>
<line x1="562.5" y1="375.0" x2="562.5" y2="381.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="562.5" y="399.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >2.5</text>
<line x1="700.0" y1="375.0" x2="700.0" y2="381.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="700.0" y="399.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >3</text>
<text x="700.0" y="418.0" text-anchor="end" fill="var(--text-secondary,#9a9a9a)" font-size="15" >a, how much the crowd believes in itself</text>
<text x="48.3" y="185.0" text-anchor="start" fill="var(--text-primary,#e8e6e3)" font-size="16" >the right price</text>
<text x="205.0" y="75.0" text-anchor="start" fill="var(--text-primary,#e8e6e3)" font-size="16" >too dear, calmly</text>
<text x="205.0" y="335.0" text-anchor="start" fill="var(--text-primary,#e8e6e3)" font-size="16" >too cheap, calmly</text>
<text x="430.5" y="38.0" text-anchor="start" fill="var(--text-primary,#e8e6e3)" font-size="16" >no pattern at all</text>
</svg>
<figcaption style="font-size:.9rem;color:var(--text-secondary,#9a9a9a);margin-top:.8rem;line-height:1.5;font-style:italic;">Where the price ends up, for each setting of the knob. One resting point, then two, then they split and split again, and then dust. There is no randomness anywhere in this picture.</figcaption>
</figure>
{{< /rawhtml >}}

That's chaos, in the technical sense, and I want you to appreciate what a slap in the face it is. The formula's completely deterministic. If you knew $x$ exactly you'd know everything for all time. But at $a = 2.9$ take two markets which differ by a billionth, one part in a thousand million, and within thirty steps or so they've got nothing to do with each other. The average stretching of a small error per step is measured by what's called the Lyapunov exponent,

$$\lambda = \lim\_{n \to \infty} \frac{1}{n} \sum\_{t=0}^{n-1} \ln \left| a - 3 x_t^2 \right| ,$$

and here it comes out at about $0.87$, positive, so that errors multiply by about $2.4$ at each step. So to someone looking from outside it looks random. It has crashes in it, bubbles, quiet stretches, it'd pass for news. They'd write articles about why it fell on Tuesday. And there isn't any why! There's nothing in there except people watching the price.

Now you'll tell me that it's rigged, my trend followers are fools, I've put stupidity in by hand. Why don't they learn? This is the good bit. William Brock and Cars Hommes, in the nineties, in Madison and Amsterdam, they let them learn. In their market everybody can choose, at each moment, between being sophisticated, which means you do the work and find out the true value, and you pay for it because research costs money, and being simple, which is free, you just say it'll be like last time. And they choose by looking at which has done better recently. It's entirely reasonable, it's what you'd do. Now watch. When the market's calm and prices are near to their value, then the sophisticated and the simple forecast practically the same thing, so why pay? So people drift towards the simple. But the simple ones, when there're enough of them, destabilise the market. The price runs off. And then being simple hurts, and it becomes worth paying for the truth, so everybody goes back to being sophisticated, the price is brought home, all's calm. So why pay?

They called it *a rational route to randomness*. And the more sensitive people are to performance, the more *rational* they are in that sense, the quicker they switch to whatever's best, then the more violent it is. They proved it, beyond some degree of responsiveness there's chaos. The calm's eating the conditions that made it calm. Hyman Minsky used to say something like it without any equations, for decades, with hardly anybody listening, that stability is destabilising, that good times make people lend to anyone, and he died in 1996, which is twelve years too early to be insufferable about it. I've written [about how that went](/finance/2008crisis/).

There's another way for rational people to break the thing, and it's shorter, and colder. It's a bank. Douglas Diamond and Philip Dybvig in 1983. A bank takes your deposits and lends them for the long term, so it can't give back everyone's money at once, and that isn't a scandal, that's what a bank is for. If you think that others will leave their money in, you leave it in, it earns interest. If you think the others will take it out, you must run, *now*, because the last in the queue gets nothing. So there are two equilibria. In both, everybody's perfectly rational and everybody's expectations are exactly right. In one there's a bank and in the other there's a smoking hole. Nothing about the bank itself tells you which. And so a rumour that a sound bank's going to fail, which is false, makes itself true by being believed. Robert Merton the sociologist gave it a name in 1948, the self-fulfilling prophecy, and he opened with precisely this story, of a bank on a Wednesday morning in 1932. (His son's the Merton of Black, Scholes and Merton. I sometimes imagine the dinners.)

So, the answer to the question, can a market be unstable because its participants are trying to be rational, yes. It's yes three times over. There's the recipe that's right for one and lethal for all. There's the learning that makes the calm and then eats it. And there's the run, where the sole rational thing to do, if you believe the others are about to, is to do it first. Rational's an adjective for a person. Nobody's ever proved that you can add it up.

And then does the efficient market have to be wrong? Grossman and Stiglitz have the most elegant reason, it was the last thing I wrote about [when I talked of information](/finance/priceofknowing/). If prices already reflect everything then no one has a reason to pay to look, so nobody looks, so the prices don't reflect anything. So the perfectly efficient market refutes itself, all on its own, without any help from psychology. There can only be an equilibrium degree of *dis*equilibrium, as they put it. And it's funny, I used to think that was a criticism, and now I think it's more a description of something alive. It's like saying nobody can be perfectly balanced on a bicycle. It's true! You can't. You're always falling a bit, to one side, then the other, and the cycling's what you do about it.

On the 16th of September 1992 Soros was betting against the pound. The British government had promised to keep it at a certain rate with the mark, and it could keep the promise for as long as people thought that it would. And that's a fixed point. And enough people stopped thinking so, partly as they knew that he had, and by the evening interest rates had been raised from ten to twelve to a promised fifteen percent in a single day, and it was over. He's said to have made a billion. And people like to say that he'd seen the pound was overvalued, that he had spotted the truth. I'm not sure there was a truth, on the Tuesday. I think there were two, and that he leant.

I keep thinking about that number I asked you for at the start. What did you say, in the end? It's only that I've been trying to work out what I'd say, and I find that it depends upon what I think of you.
