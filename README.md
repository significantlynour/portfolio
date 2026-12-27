# Fatema Nourzaie | Data Science Portfolio

An interactive portfolio covering experimentation, causal inference, machine learning and analytics engineering.

**View it live:** https://significantlynour.github.io/portfolio

## Try the experiment

The page includes a simulated A/B test called "Real win or lucky streak?"

- Click **Add 200 people** to collect more data (100 per variant).
- Watch the two curves narrow as uncertainty shrinks.
- Choose **Ship B** or **Keep A** when you're ready to make the call.
- See whether the difference was real, then run a new test.

## How it works

- **Data:** each visitor is a simulated Bernoulli trial. The true effect is chosen at random and hidden until you decide.
- **Model:** each variant has a Beta-Binomial posterior with a uniform Beta(1, 1) prior.
- **Decision metric:** the probability that B beats A, using a normal approximation to the difference between the posteriors.
- **Takeaway:** stopping as soon as a result looks good makes it easy to ship a lucky streak.

All data in the simulation is made up.

## Built with

- HTML, CSS and vanilla JavaScript
- SVG curves drawn from the posterior distributions
- No frameworks, build step or external requests

## Run it locally

```bash
git clone https://github.com/significantlynour/portfolio.git
cd portfolio
open index.html
```

`open` works on macOS. On Windows, use `start index.html`.

## Contact

[LinkedIn](https://www.linkedin.com/in/fatemanour/)
