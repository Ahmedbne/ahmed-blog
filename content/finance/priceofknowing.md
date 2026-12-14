+++
date = '2026-08-30T15:18:00+01:00'
draft = false
title = 'The Price of Knowing: An Information-Theoretic Approach to Wealth and Investment'
math = true
showtoc = false
+++

Suppose a little bird tells you something. I don't want to know which bird, and I don't want to know how you came to be on speaking terms. It tells you something about tomorrow, not everything, just a hint, it's a bird that's right rather more often than it's wrong. How much should you pay for it?

I mean it as a question with a number at the end. How many euros of seed? Because we say that information's valuable, everybody says it, knowledge is power and so on, it's carved over the doors of libraries, and nobody ever tells you the exchange rate. And there is one. There's an exact rate at which knowing turns into money, it was found in 1956 by a chain-smoking Texan at Bell Labs, and it's so clean that the first time you see it you suspect somebody's pulling your leg. The unit of knowledge is the bit. The unit of wealth is, well, I'll come to that, but it isn't the euro, and that turns out to be half of the secret.

Let me start from the other end, with a coin. A slightly crooked one. It comes up heads sixty percent of the time, you know it does, and there's some benevolent lunatic who'll take your bets at even money, as many as you like, all evening. This isn't a fairy tale, by the way, two people called Victor Haghani and Richard Dewey actually did it. They sat sixty-one people down, students of finance a lot of them and some young professionals, gave them twenty-five dollars each and half an hour and precisely this coin, and told them, it's biased, sixty percent, off you go. It's the nearest thing to free money you're ever likely to be offered. And nearly a third of them went bust. Bust! With the coin on their side! Some bet the whole lot on one toss. Some of them bet on tails, I'd love to have had a word with those.

(Haghani, I should mention, had been one of the partners of Long-Term Capital Management, whose sad story I've told [elsewhere](/math/noarbitrage/). So he knew a thing or two about having the odds in your favour and losing everything. I find it rather moving that he went on to spend his time teaching people how much to bet.)

So how much *do* you bet? Let's think it through. Your first idea, if you've had a decent education, is to maximise your expected wealth. Each euro you stake on heads comes back as two with probability $0.6$ and as nothing with probability $0.4$, so on average as $1.20$. A gain of twenty percent! So stake as much as you can. Stake everything. And then next round again everything, since the argument hasn't changed. And your average wealth grows like $1.2^n$, it's magnificent, after a hundred tosses the average is up some eighty million times. There's just one fly in the ointment, which is that you're ruined. You're ruined with probability $1 - 0.6^{100}$, which is to say you're ruined. The whole of that gigantic average is sitting in one single preposterous universe in which heads came up a hundred times running, and in that universe you own the planet, and in all the others you're walking home.

So the average has lied to us. It's done nothing wrong, it's added up and divided just as it's supposed to, only it's answered a question that nobody asked. You don't live in the average of all the universes. You live in one of them, and you live in it one round after another, and what happens along one line isn't what happens across all of them.

Now look at it the way John Kelly looked at it. Say you bet a fixed fraction $f$ of whatever you've got, each time. Win, and your fortune's multiplied by $1+f$. Lose, and it's multiplied by $1-f$. After $n$ rounds with $W$ wins and $L$ losses you've got

$$V_n = V_0 (1+f)^W (1-f)^L ,$$

and the order doesn't matter, which is a first pleasant surprise. It's a product, and products are nasty, so take the logarithm and it becomes a sum, and sums are our friends, since for sums there's the law of large numbers,

$$\frac{1}{n} \log \frac{V_n}{V_0} = \frac{W}{n} \log(1+f) + \frac{L}{n} \log(1-f) \ \longrightarrow \ g(f) = p \log(1+f) + (1-p) \log(1-f) ,$$

with probability one. Not on average. With probability *one*, in your own universe, the one with the cold tea in it. Your fortune grows like $e^{n g(f)}$, and $g$ is an actual property of your actual life. So maximise that. Differentiate,

$$g^{\prime}(f) = \frac{p}{1+f} - \frac{1-p}{1-f} = 0 \quad \Longrightarrow \quad f^\* = 2p - 1 ,$$

and with $p = 0.6$ it's a fifth. Bet twenty percent of what you have, each time, no more and no less. It's a maximum because $g$ is concave, the logarithm sees to that. And I'd like you to look at the shape of the thing, since it's got a moral in it, in fact I think it's got several.

{{< rawhtml >}}
<figure style="margin:2.5rem 0;">
<svg viewBox="0 0 720 400" role="img" aria-label="Growth rate against fraction staked for a coin with sixty percent heads: a maximum at twenty percent, zero at about thirty-nine percent, and steeply negative beyond." style="width:100%;height:auto;display:block;font-family:'Crimson Pro',Georgia,serif;">
<polygon points="70.0,130 70.0,130.0 72.0,128.6 74.0,127.2 76.0,125.8 78.0,124.5 80.0,123.1 82.0,121.8 84.0,120.5 86.1,119.2 88.1,117.9 90.1,116.6 92.1,115.3 94.1,114.1 96.1,112.8 98.1,111.6 100.1,110.4 102.1,109.2 104.1,108.0 106.1,106.8 108.1,105.7 110.1,104.5 112.1,103.4 114.1,102.3 116.2,101.1 118.2,100.0 120.2,99.0 122.2,97.9 124.2,96.8 126.2,95.8 128.2,94.8 130.2,93.7 132.2,92.7 134.2,91.7 136.2,90.8 138.2,89.8 140.2,88.8 142.2,87.9 144.2,87.0 146.3,86.0 148.3,85.1 150.3,84.2 152.3,83.4 154.3,82.5 156.3,81.7 158.3,80.8 160.3,80.0 162.3,79.2 164.3,78.4 166.3,77.6 168.3,76.8 170.3,76.1 172.3,75.3 174.3,74.6 176.4,73.9 178.4,73.1 180.4,72.5 182.4,71.8 184.4,71.1 186.4,70.4 188.4,69.8 190.4,69.2 192.4,68.6 194.4,68.0 196.4,67.4 198.4,66.8 200.4,66.2 202.4,65.7 204.4,65.1 206.5,64.6 208.5,64.1 210.5,63.6 212.5,63.1 214.5,62.6 216.5,62.2 218.5,61.7 220.5,61.3 222.5,60.9 224.5,60.5 226.5,60.1 228.5,59.7 230.5,59.3 232.5,59.0 234.5,58.6 236.6,58.3 238.6,58.0 240.6,57.7 242.6,57.4 244.6,57.1 246.6,56.9 248.6,56.6 250.6,56.4 252.6,56.2 254.6,56.0 256.6,55.8 258.6,55.6 260.6,55.4 262.6,55.3 264.6,55.1 266.7,55.0 268.7,54.9 270.7,54.8 272.7,54.7 274.7,54.6 276.7,54.6 278.7,54.5 280.7,54.5 282.7,54.5 284.7,54.5 286.7,54.5 288.7,54.5 290.7,54.5 292.7,54.6 294.7,54.7 296.8,54.7 298.8,54.8 300.8,54.9 302.8,55.1 304.8,55.2 306.8,55.3 308.8,55.5 310.8,55.7 312.8,55.9 314.8,56.1 316.8,56.3 318.8,56.5 320.8,56.8 322.8,57.0 324.8,57.3 326.9,57.6 328.9,57.9 330.9,58.2 332.9,58.5 334.9,58.9 336.9,59.3 338.9,59.6 340.9,60.0 342.9,60.4 344.9,60.8 346.9,61.3 348.9,61.7 350.9,62.2 352.9,62.7 354.9,63.1 357.0,63.7 359.0,64.2 361.0,64.7 363.0,65.3 365.0,65.8 367.0,66.4 369.0,67.0 371.0,67.6 373.0,68.2 375.0,68.9 377.0,69.5 379.0,70.2 381.0,70.9 383.0,71.6 385.1,72.3 387.1,73.0 389.1,73.8 391.1,74.5 393.1,75.3 395.1,76.1 397.1,76.9 399.1,77.7 401.1,78.6 403.1,79.4 405.1,80.3 407.1,81.2 409.1,82.1 411.1,83.0 413.1,83.9 415.2,84.9 417.2,85.9 419.2,86.8 421.2,87.8 423.2,88.9 425.2,89.9 427.2,90.9 429.2,92.0 431.2,93.1 433.2,94.2 435.2,95.3 437.2,96.4 439.2,97.5 441.2,98.7 443.2,99.9 445.3,101.1 447.3,102.3 449.3,103.5 451.3,104.8 453.3,106.0 455.3,107.3 457.3,108.6 459.3,109.9 461.3,111.2 463.3,112.6 465.3,114.0 467.3,115.3 469.3,116.7 471.3,118.2 473.3,119.6 475.4,121.1 477.4,122.5 479.4,124.0 481.4,125.5 483.4,127.0 485.4,128.6 487.2,130" fill="#c9a227" opacity=".16"/>
<line x1="70.0" y1="130.0" x2="690.0" y2="130.0" stroke="#444" stroke-width="1.5" />
<line x1="70.0" y1="30.0" x2="70.0" y2="390.0" stroke="#444" stroke-width="1.5" />
<polyline points="70.0,130.0 72.0,128.6 74.0,127.2 76.0,125.8 78.0,124.5 80.0,123.1 82.0,121.8 84.0,120.5 86.1,119.2 88.1,117.9 90.1,116.6 92.1,115.3 94.1,114.1 96.1,112.8 98.1,111.6 100.1,110.4 102.1,109.2 104.1,108.0 106.1,106.8 108.1,105.7 110.1,104.5 112.1,103.4 114.1,102.3 116.2,101.1 118.2,100.0 120.2,99.0 122.2,97.9 124.2,96.8 126.2,95.8 128.2,94.8 130.2,93.7 132.2,92.7 134.2,91.7 136.2,90.8 138.2,89.8 140.2,88.8 142.2,87.9 144.2,87.0 146.3,86.0 148.3,85.1 150.3,84.2 152.3,83.4 154.3,82.5 156.3,81.7 158.3,80.8 160.3,80.0 162.3,79.2 164.3,78.4 166.3,77.6 168.3,76.8 170.3,76.1 172.3,75.3 174.3,74.6 176.4,73.9 178.4,73.1 180.4,72.5 182.4,71.8 184.4,71.1 186.4,70.4 188.4,69.8 190.4,69.2 192.4,68.6 194.4,68.0 196.4,67.4 198.4,66.8 200.4,66.2 202.4,65.7 204.4,65.1 206.5,64.6 208.5,64.1 210.5,63.6 212.5,63.1 214.5,62.6 216.5,62.2 218.5,61.7 220.5,61.3 222.5,60.9 224.5,60.5 226.5,60.1 228.5,59.7 230.5,59.3 232.5,59.0 234.5,58.6 236.6,58.3 238.6,58.0 240.6,57.7 242.6,57.4 244.6,57.1 246.6,56.9 248.6,56.6 250.6,56.4 252.6,56.2 254.6,56.0 256.6,55.8 258.6,55.6 260.6,55.4 262.6,55.3 264.6,55.1 266.7,55.0 268.7,54.9 270.7,54.8 272.7,54.7 274.7,54.6 276.7,54.6 278.7,54.5 280.7,54.5 282.7,54.5 284.7,54.5 286.7,54.5 288.7,54.5 290.7,54.5 292.7,54.6 294.7,54.7 296.8,54.7 298.8,54.8 300.8,54.9 302.8,55.1 304.8,55.2 306.8,55.3 308.8,55.5 310.8,55.7 312.8,55.9 314.8,56.1 316.8,56.3 318.8,56.5 320.8,56.8 322.8,57.0 324.8,57.3 326.9,57.6 328.9,57.9 330.9,58.2 332.9,58.5 334.9,58.9 336.9,59.3 338.9,59.6 340.9,60.0 342.9,60.4 344.9,60.8 346.9,61.3 348.9,61.7 350.9,62.2 352.9,62.7 354.9,63.1 357.0,63.7 359.0,64.2 361.0,64.7 363.0,65.3 365.0,65.8 367.0,66.4 369.0,67.0 371.0,67.6 373.0,68.2 375.0,68.9 377.0,69.5 379.0,70.2 381.0,70.9 383.0,71.6 385.1,72.3 387.1,73.0 389.1,73.8 391.1,74.5 393.1,75.3 395.1,76.1 397.1,76.9 399.1,77.7 401.1,78.6 403.1,79.4 405.1,80.3 407.1,81.2 409.1,82.1 411.1,83.0 413.1,83.9 415.2,84.9 417.2,85.9 419.2,86.8 421.2,87.8 423.2,88.9 425.2,89.9 427.2,90.9 429.2,92.0 431.2,93.1 433.2,94.2 435.2,95.3 437.2,96.4 439.2,97.5 441.2,98.7 443.2,99.9 445.3,101.1 447.3,102.3 449.3,103.5 451.3,104.8 453.3,106.0 455.3,107.3 457.3,108.6 459.3,109.9 461.3,111.2 463.3,112.6 465.3,114.0 467.3,115.3 469.3,116.7 471.3,118.2 473.3,119.6 475.4,121.1 477.4,122.5 479.4,124.0 481.4,125.5 483.4,127.0 485.4,128.6 487.4,130.1 489.4,131.7 491.4,133.3 493.4,134.9 495.4,136.6 497.4,138.2 499.4,139.9 501.4,141.6 503.4,143.3 505.5,145.0 507.5,146.8 509.5,148.5 511.5,150.3 513.5,152.1 515.5,153.9 517.5,155.8 519.5,157.7 521.5,159.5 523.5,161.4 525.5,163.4 527.5,165.3 529.5,167.3 531.5,169.2 533.5,171.2 535.6,173.3 537.6,175.3 539.6,177.4 541.6,179.4 543.6,181.5 545.6,183.7 547.6,185.8 549.6,188.0 551.6,190.2 553.6,192.4 555.6,194.6 557.6,196.9 559.6,199.1 561.6,201.4 563.6,203.7 565.7,206.1 567.7,208.4 569.7,210.8 571.7,213.2 573.7,215.6 575.7,218.1 577.7,220.5 579.7,223.0 581.7,225.6 583.7,228.1 585.7,230.7 587.7,233.2 589.7,235.8 591.7,238.5 593.7,241.1 595.8,243.8 597.8,246.5 599.8,249.2 601.8,252.0 603.8,254.8 605.8,257.6 607.8,260.4 609.8,263.2 611.8,266.1 613.8,269.0 615.8,271.9 617.8,274.9 619.8,277.8 621.8,280.8 623.8,283.9 625.9,286.9 627.9,290.0 629.9,293.1 631.9,296.2 633.9,299.4 635.9,302.6 637.9,305.8 639.9,309.0 641.9,312.3 643.9,315.6 645.9,318.9 647.9,322.3 649.9,325.6 651.9,329.0 653.9,332.5 656.0,335.9 658.0,339.4 660.0,342.9 662.0,346.5 664.0,350.1 666.0,353.7 668.0,357.3 670.0,361.0" fill="none" stroke="#c9a227" stroke-width="2.5"/>
<line x1="177.1" y1="127.0" x2="177.1" y2="133.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="177.1" y="153.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >10%</text>
<line x1="284.3" y1="127.0" x2="284.3" y2="133.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="284.3" y="153.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >20%</text>
<line x1="391.4" y1="127.0" x2="391.4" y2="133.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="391.4" y="153.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >30%</text>
<line x1="605.7" y1="127.0" x2="605.7" y2="133.0" stroke="var(--text-secondary,#9a9a9a)" stroke-width="1.5" />
<text x="605.7" y="153.0" text-anchor="middle" fill="var(--text-secondary,#9a9a9a)" font-size="15" >50%</text>
<circle cx="284.3" cy="54.5" r="5" fill="#c9a227" stroke="var(--bg-primary,#0a0a0a)" stroke-width="2"/><text x="284.3" y="40.5" text-anchor="middle" fill="var(--text-primary,#e8e6e3)" font-size="17" >Kelly: bet a fifth, gain 0.029 bits a toss</text>
<circle cx="487.2" cy="130" r="5" fill="var(--text-primary,#e8e6e3)" stroke="var(--bg-primary,#0a0a0a)" stroke-width="2"/><text x="499.2" y="116.0" text-anchor="start" fill="var(--text-primary,#e8e6e3)" font-size="17" >beyond here, ruin</text>
<text x="690.0" y="172.0" text-anchor="end" fill="var(--text-secondary,#9a9a9a)" font-size="15" >fraction staked</text>
<text x="80.0" y="384.0" text-anchor="start" fill="var(--text-secondary,#9a9a9a)" font-size="15" >growth per toss, in doublings</text>
</svg>
<figcaption style="font-size:.9rem;color:var(--text-secondary,#9a9a9a);margin-top:.8rem;line-height:1.5;font-style:italic;">How fast your fortune grows, according to how much of it you stake on a coin that lands heads 60% of the time. Timid on the left, dead on the right.</figcaption>
</figure>
{{< /rawhtml >}}

It climbs, gently, it's nearly flat around the top, and then it falls off a cliff. At around thirty-nine percent it crosses zero, and beyond that your wealth goes to nothing with probability one, on a coin that favours you! At fifty percent a stake, after a hundred tosses, the average wealth is nearly fourteen thousand times what you started with, and the typical wealth is three hundredths of it. And look at the left hand side. If you bet only half of what Kelly says, ten percent, you still get three quarters of the growth. So being too timid costs you a little and being too bold costs you the lot. It isn't symmetrical in the least. Every sensible gambler bets less than Kelly, half Kelly, a third, since they don't really *know* it's sixty percent, they only think so, and the cliff's on one side only. I sometimes feel that this one picture would've done for me what several years of good advice didn't.

Right. But I said bits. Where are the bits? Put the best $f$ back into $g$ and see how fast you grow. With $f = 2p-1$ we have $1 + f = 2p$ and $1 - f = 2(1-p)$, and with the logarithms in base two,

$$g(f^\*) = p \log_2 (2p) + (1-p) \log_2 (2(1-p)) = 1 + p \log_2 p + (1-p)\log_2 (1-p) .$$

And at this point anyone who's ever met Claude Shannon drops their biscuit.

Because there's a quantity, Shannon wrote it down in 1948, for the purpose of sending telephone calls along wires. He wanted to measure how much you don't know. You have some random thing $X$, with probabilities $p_1, \dots, p_m$, and he says, the uncertainty is

$$H(X) = - \sum\_{i} p_i \log_2 p_i ,$$

and he called it entropy, on the advice of John von Neumann, so the story goes, who told him that it'd already got that name in physics and that in any case nobody knows what entropy really is, so in a debate he'd always have the advantage. What does it measure? It's the number of yes-or-no questions you need, on average, if you ask them as cleverly as can be, to find out what $X$ is. A fair coin, one question, one bit. Thirty-two equally likely horses, five questions, five bits, is it in the first half, is it in the first quarter. But if one horse wins nearly always you'd start with, is it that one, and you'd usually be finished, and the entropy's small. And Shannon proved, it's in the appendix, that if you want a measure of uncertainty that's continuous, that goes up with the number of equally likely possibilities, and where breaking one choice into two successive ones gives the same total, then there isn't any other formula. You've no choice. It's that one or it's nothing, up to the unit.

So now read Kelly's line again,

$$g(f^\*) = 1 - H(p) .$$

The best possible growth of your fortune, in doublings per toss, is one bit minus the uncertainty that's left. It's the number of bits you know! If the coin's fair, then $H = 1$, you know nothing, you grow at zero, go home. If the coin's got two heads, $H = 0$, you know everything, you double each time. And with sixty percent, $H = 0.971$, so you know $0.029$ bits, and your money doubles about every thirty-four tosses. Which doesn't sound like very much, until you work out that after a thousand tosses it's multiplied by five hundred million or so.

The man was at Bell Labs, working a few doors from Shannon. The paper's called *A New Interpretation of Information Rate*, and the title's so dull because the management was nervous, AT&T had been providing telephone lines to bookmakers and didn't want the word gambling on one of its publications. I think it's one of the great comic titles. It's as though somebody had published the treasure map as *Some Remarks on Topography*. Kelly died on a pavement in Manhattan at forty-one, in 1965, of a brain haemorrhage, and as far as anybody knows he never made a penny from it.

Now the proper theorem, and for this we need horses again. I seem to need horses for everything. There are $m$ of them. Horse $i$ wins with probability $p_i$, and the bookmaker pays $o_i$ for one. You split your whole fortune among them, a fraction $b_i$ on horse $i$, with $\sum b_i = 1$ (you can bet on all of them, why not, it's even a good idea). If horse $i$ wins, your fortune's multiplied by $b_i o_i$. So the growth rate is

$$G(b) = \sum_i p_i \log_2 (b_i o_i) ,$$

and what's the best $b$? You'd think it depends on the odds. Surely it does, surely you'd put more money where the odds are generous.

**Theorem (Kelly).** *The growth rate is largest when $b_i = p_i$ for each $i$, whatever the odds, and then*

$$G^\* = \sum_i p_i \log_2 o_i - H(p) .$$

**Proof.** Compare any other way of betting with this one. The odds cancel,

$$G(p) - G(b) = \sum_i p_i \log_2 \frac{p_i o_i}{b_i o_i} = \sum_i p_i \log_2 \frac{p_i}{b_i} = D(p \Vert b) ,$$

and this last thing, which is called the relative entropy, or the Kullback–Leibler divergence if you're trying to impress someone, is never negative. Why? Since $\ln x \le x - 1$, always, the logarithm lies under its tangent,

$$-D(p \Vert b) \cdot \ln 2 = \sum_i p_i \ln \frac{b_i}{p_i} \le \sum_i p_i \left( \frac{b_i}{p_i} - 1 \right) \le 1 - 1 = 0 ,$$

with equality only if $b = p$. $\blacksquare$

It's called betting your beliefs. Don't look at the odds! Put your money in proportion to what you think will happen, and stop. I find it almost monastic. And look what else it's just told us. If you believe $b$ and the truth's $p$, then the amount by which you fall short, per race, in doublings, is exactly $D(p \Vert b)$. It's the price of being wrong. Every bit of distance between what you believe and what's the case is billed to you, exactly, round after round. And if the bookmaker's offering odds $o_i = 1/r_i$, fair odds according to some belief $r$ of his own, then your growth is

$$\sum_i p_i \log_2 \frac{b_i}{r_i} = D(p \Vert r) - D(p \Vert b) ,$$

so you make money if and only if you're less wrong than he is. Not if you're right! Nobody's ever right. If you're *less wrong than the price*. It's the whole of investment in one line and I've seen it on no one's wall.

And now the bird.

Let $X$ be the winner, and let $Y$ be what the bird says before the race. The bird isn't perfect. What it does is to change your probabilities, from $p(x)$ to $p(x \mid y)$, and the machinery for that's two hundred and sixty years old, it was found among the papers of a Presbyterian minister in Tunbridge Wells after he was dead,

$$p(x \mid y) = \frac{p(y \mid x) p(x)}{p(y)} .$$

That's Bayes. And I'd stay a moment to point out that it's an extremely polite formula. What you thought before, multiplied by how well each possibility explains what you've just heard. It doesn't tell you what to believe at the outset and it won't let you ignore the news either. If somebody believes a thing with probability zero then nothing that's ever said to them can move it, zero times anything, and I'm sure you've met them.

So, you hear $y$, and you bet your new beliefs, $b(x \mid y) = p(x \mid y)$. How much faster do you grow?

**Theorem (Kelly, 1956).** *The increase in the best growth rate, thanks to $Y$, is*

$$\Delta G = H(X) - H(X \mid Y) = I(X; Y) .$$

**Proof.** Without the bird, $G^\* = \sum_x p(x) \log_2 o(x) - H(X)$. With the bird saying $y$, the same theorem, applied to the conditional probabilities, gives $\sum_x p(x \mid y) \log_2 o(x) - H(X \mid Y = y)$. Average this over everything that the bird might say. The first terms average to just the same as before, because $\sum_y p(y) p(x \mid y) = p(x)$, the odds don't care about your bird. So what remains is the difference of the entropies. $\blacksquare$

That's it. And the thing on the right, $I(X;Y)$, is the mutual information, it's Shannon's other great quantity, the amount by which hearing $Y$ reduces, on average, your uncertainty about $X$. It had been invented to say how many bits per second you could squeeze through a noisy wire. The very same number. A noisy telephone line, and a corrupt stable boy, are the same object, and the most that the line can carry is the most that the boy can make you. So there's the exchange rate. One bit, one doubling. If your bird says which of two equally matched horses is going to win, at fair odds, and it's right four times out of five, then the mutual information is $1 - H(0.8) = 0.278$ bits, and your fortune doubles every three and a half races or so, and no one, with any strategy, however brilliant, can do better with that same bird. It isn't a tip about how to do well. It's a *ceiling*.

Shannon himself, and Edward Thorp, took it seriously enough to build a computer the size of a cigarette packet, in 1961, which you wore on your body with a switch in your shoe, to time the ball at roulette. They went to Las Vegas with their wives. It worked! The wires kept breaking. It's very likely the first wearable computer there ever was and it was made to cheat at roulette. I do love our species.

But a horse race is a bit special, isn't it. Exactly one horse wins and all the others pay nothing. What about an actual market, with shares that wander up and down? There's a theorem of Andrew Barron and Thomas Cover, from 1988, and it says that for any market whatsoever, side information $Y$ about the returns $X$ increases the best growth rate by at most the mutual information,

$$0 \le \Delta G \le I(X; Y) ,$$

and the proof's the one we've done, let me show you, it's too good to leave out. Let $b_y$ be the best portfolio if you've heard $y$, and $b$ the best if you haven't. The gain, having heard $y$, is the average of $\log_2 (b_y \cdot X / b \cdot X)$ under the conditional distribution $f(x \mid y)$. Multiply and divide within the logarithm by $f(x)/f(x \mid y)$. One part is the average of $\log_2 (f(x \mid y)/f(x))$, which when averaged over $y$ is exactly $I(X;Y)$. The other part is

$$\int f(x \mid y) \log_2 \left( \frac{b_y \cdot x}{b \cdot x} \cdot \frac{f(x)}{f(x \mid y)} \right) dx \ \le \ \log_2 \int f(x) \frac{b_y \cdot x}{b \cdot x} dx \ \le \ \log_2 1 = 0 ,$$

where first you've used that the logarithm's concave (Jensen), and then that $b$ was the best under $f$, which forces $\mathbb{E}[ b^{\prime} \cdot X / b \cdot X ] \le 1$ for every other portfolio $b^{\prime}$, since otherwise you'd improve by moving a little towards it. $\blacksquare$ So in the general market the bits are still the ceiling. You may not reach it, perhaps there's no instrument that lets you use what you know, I know all sorts of things that I can't find anybody to bet on, but you can't break it.

There's a consequence I'd like to nail to the door of every seller of trading systems. In information theory there's an elementary thing called the data processing inequality, if $Z$ is computed out of $Y$ then $I(X; Z) \le I(X; Y)$. You can't make information by stirring. You take the past prices, and you compute the moving average, the moving average of the moving average, you draw the head and the shoulders, you put it through a neural network with a billion parameters, and you can *find* what was there, and that may be very hard and worth a fortune, but if the prices held a hundredth of a bit about tomorrow then a hundredth of a bit's what there is, till kingdom come.

Let's put some realistic numbers on this, because a bit a day is absurd, nobody's got a bit a day. Say your signal's correlation with tomorrow's return is $\rho = 0.05$. Five percent. It's pathetic, it explains a quarter of a percent of the variance, if you plotted it you'd see a round cloud and your friends would be kind about it. For Gaussian variables there's a nice formula,

$$I = -\frac{1}{2} \ln (1 - \rho^2) ,$$

in natural units, where one unit is one multiplication by $e$, and for $\rho = 0.05$ it's $0.00125$. Nothing! A crumb! But there are 252 trading days in a year, so if you can do it every day and if the days are independent it's $0.315$ in a year, and $e^{0.315} = 1.37$. Thirty-seven percent growth a year, from a cloud. If, if, if. No costs, the right size of bet, and a correlation that's really there and doesn't pack its bags the moment you look at it.

And here's a little miracle of consistency. People in the investment trade measure themselves with the Sharpe ratio, the average excess return over its standard deviation, and they've got a rule of thumb, due to Richard Grinold, that your ratio is your skill times the square root of the number of independent bets. So, $0.05 \times \sqrt{252} = 0.79$. And for a continuous gambler with Sharpe ratio $S$, betting the Kelly way, the growth's known to be $S^2/2$ (maximise $f\mu - f^2\sigma^2/2$ and you'll find it in one line). And $0.79^2/2 = 0.315$. The same. It's the same number! The fund manager's ratio and the telephone engineer's bits, meeting by accident on a station platform, and they turn out to be related.

Now let me be a nuisance and push it until it breaks, I can't help it. What if you know something *exactly*? Say a stock follows our old friend Brownian motion and an insider knows precisely where it's going to end up at time $T$. Not the route, just the destination. How much is that worth, in growth? If you know the end point $W_T$ and you're now at $W_t$, then you know there's an average pull towards the end, the remaining distance over the remaining time, $(W_T - W_t)/(T-t)$, and the growth you get from a pull of that size is half its square. The typical square of the distance is $T - t$. So at every moment you're earning at rate

$$\frac{1}{2} \mathbb{E}\left[ \left( \frac{W_T - W_t}{T - t} \right)^2 \right] = \frac{1}{2(T-t)} , \qquad \text{and} \qquad \int_0^T \frac{dt}{2(T-t)} = \infty .$$

Infinite! Pikovsky and Karatzas worked on this in 1996. All your fortune's made in the last seconds before the bell, when the remaining time's going to nothing and you know that it's *got* to get there. And if you think in bits it's obvious that it should be infinite, because a real number, known exactly, has got infinitely many digits. It's an infinite amount of information and you're paid for all of it. But let the insider's knowledge be a tiny bit blurred, give them the destination plus some small noise, and at once it's finite, it's the mutual information again. I find that enormously comforting. Nature's refusing to give out infinite money and the way she does it is to be a little vague.

I've been carrying an objection in my pocket all this time and it's getting heavy, so let me take it out. Paul Samuelson loathed all this. He thought that it was a confusion, and he thought so for decades, and in 1979 he wrote a paper against it in which each word, except the last, has only one syllable. *Why we should not make mean log of wealth big though years to act are long.* I swear to you. His point was that who says you want to maximise the logarithm? Kelly will beat any other strategy in the long run with probability tending to one, yes, granted, that's a theorem. But a tiny probability of something else may matter to you, it's a matter of taste, of what you're afraid of. If your utility is not logarithmic then it's not your best bet and no law of large numbers can tell you what you ought to want. And he's right! Strictly, he's right. The growth rate's a fact, and wanting it is a choice. It was Daniel Bernoulli's choice in 1738, as it happens, the logarithm, two hundred years before any of them, for a completely different reason, he only thought that a ducat means more to a beggar than to a prince. The gambler who only cared about never being ruined and the moralist who cared about beggars came to the same function by different roads, and I've never quite got over it.

But there's one more problem and it's the one that keeps me company at night. All this was for you, alone, with your bird, and a bookmaker who doesn't know about it. What if everybody's got the bird? Then the odds move. The bookmaker's no fool, or if he is he'll be replaced by one who isn't. If everybody knows $Y$ then the prices become $r(x) = p(x \mid y)$, and your growth, $D(p \Vert r) - D(p \Vert b)$, goes to zero, or less. The information's all still there, it's as true as it was yesterday, there are just as many bits in it, and it isn't worth a farthing. So it wasn't the knowing that paid. It was the knowing what others didn't. It's the *difference* between two distributions, yours and the price. And Sandy Grossman and Joseph Stiglitz in 1980 made a paradox out of that, if prices contained everything then nobody would pay to find out anything, and then who'd put it into the prices? So there must remain just enough ignorance in the world to pay the wages of those who're removing it.

Which is, when you turn it over, a strange sort of commodity. I can sell you a loaf and then I haven't got the loaf. If I sell you what I know then I still know it, but it's worth less, to both of us. You can't even let the buyer inspect it, because once they've seen it they've got it. And you can't tell them how good it is without giving a little bit away. It's the only thing I can think of that you destroy by sharing and that you can't use without sharing, since each time you bet on what you know the price moves and whispers it to everyone.

There's that old tale of Nathan Rothschild at the Stock Exchange in June 1815, leaning against his pillar, knowing before anyone in London that Wellington had won at Waterloo, and looking miserable, and selling, so that everybody would think it was lost, and then buying the lot. It isn't true, it was made up decades later and by rather nasty people for rather nasty reasons. But I notice that what makes it a good story isn't that he knew. It's that he had to stand there, with the largest number of bits in England in his waistcoat pocket, and keep his face still.
