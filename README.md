# Chor Seekho

Sixty thieves with small brains come to rob your safe every night for ten nights. They learn. You move things around.

**Play it: https://shineyrbl-byte.github.io/chor-seekho/**

![Chor Seekho](screenshot.png)

## How to play

- Spend ₹500 on guards, dogs and traps, and tap the plan to place them. Tap one again to pick it up.
- Press **Lights out** and watch. A guard looks round slowly, a dog sleeps and wakes, and a trap catches only the first thief to step on it.
- Each thief who gets out takes ₹30. Survive ten nights with money left.
- The thieves practise against last night’s house, so the same plan stops working.

## How it works

- Every thief is a small neural network (21 inputs, 10 hidden, 2 outputs). It senses the way to the safe, the walls and the danger around it, and decides where to step.
- Nobody trains them by hand. The best ones are copied with small random changes, and the copies practise between nights. This is called neuroevolution.
- The picture under the game shows what the leading thief is sensing and deciding at that moment.
- In the tests, a house that never changes loses a lot more than one that is rearranged every night.

## Run it

Plain HTML, CSS and JavaScript. There is nothing to install or build.

```
npm run dev    # http://localhost:4190
npm test       # checks the rules
```
