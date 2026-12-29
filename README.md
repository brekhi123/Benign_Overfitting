# Benign Overfitting in Binary Linear Classification

*University of Toronto · Department of Statistical Sciences · Summer 2025*

**Can a classifier fit every training example, including mislabeled ones, and still predict well on new data?**

That surprising outcome is called **benign overfitting**. I explored it through a collaborative research poster on linear support vector machines (SVMs).

## The intuition

Each observation contains a shared signal and its own random noise. In high dimensions, the noise vectors of different observations can point in nearly perpendicular directions. This is called **near-orthogonality**.

The noise in a new observation is then unlikely to align closely with the noise the classifier memorized during training. That memorized noise can have little influence on the new prediction, leaving the shared signal to guide it.

## What I learned

In our simulations, each label had a 20% chance of being flipped. That set a **20% noise floor** for test error. We varied α, which controls how often extreme noise values occur.

As we added features, test error approached 20% for α = 2, 4 and 10. At α = 1, it stayed higher and varied more across trials.

**α = 2 stood out.** Test error approached the noise floor even though the theory we studied gave no guarantee in this case.

## Research poster

[View the full-size poster](poster.png)

![Universality of Benign Overfitting in Binary Linear Classification](poster.png)

**Authors** · Omerzahid Ali, Bishneet Rekhi, Ishaan Goswami and Kyle Sung
