![Neuro Pet](banner.svg)

# Neuro Pet

A pastel pocket pet made of one neuron. Its mood runs on four simplified brain chemicals: dopamine, serotonin, cortisol and sleep pressure.

[Try it live](https://koushiki1122.github.io/neuro-pet/)

## How to use

- Care for your pet with **Play**, **Sunny walk**, **Learn**, **Nap**, **Coffee** and **Cuddle**, or use the A, B and C buttons on the toy (A and C choose an action, B does it).
- Each action nudges the four bars and shows a one-line fact about what that chemical does.
- **Learn** grows a new dendrite on your pet, a small picture of neuroplasticity.
- **Coffee** blocks sleep pressure for a while, then it comes back with interest, like caffeine does.
- The pet's face and mood change with the bars: happy, chill, sleepy, stressed, wired or down.

## Data you can download

You can save a CSV to your own device with these columns:

```
time,action,dopamine,serotonin,cortisol,sleep_pressure,synapses
```

Each row is one care action and the bar values right after it.

## Privacy

Everything runs in your browser. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D (the pixel pet), plain HTML, CSS and JavaScript. A single `index.html`, no build step. To run it locally, open the file in a browser.

## Note

This is a learning tool and a demonstration, not a validated research instrument. The four bars are a deliberate simplification of real brain chemistry.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
