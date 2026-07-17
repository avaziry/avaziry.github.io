---
layout: post
title: "Slow-scale motion of a single spike"
date: 2026-07-15
kind: "A worked note"
math: true
---

This is a template note, written in **Markdown** — replace it with your own.
To write a new one, copy this file, rename it with today's date
(`YYYY-MM-DD-some-title.md`), and edit. It appears on the Writing page
automatically. No HTML, no list to update.

## The idea in one line

A spike sitting at position $x_0(t)$ doesn't stay put: it drifts slowly, and to
leading order that drift is a gradient flow of a potential built from the
Green's function of the domain.

Concretely, the reduced dynamics take the form

$$ \frac{dx_0}{dt} = -\,\gamma\, \nabla_{x_0}\, \mathcal{H}(x_0), $$

where $\mathcal{H}$ is the regular part of the Green's function and $\gamma > 0$
collects the constants from the inner problem.

> A localized peak, left alone, will migrate toward the configuration that
> minimizes its interaction energy.

## A snippet of code

```matlab
% integrate the reduced spike ODE
x = x0;
for k = 1:N
    x = x - dt * gamma * gradH(x);
end
```

That's the whole template. Delete this and write something real.
