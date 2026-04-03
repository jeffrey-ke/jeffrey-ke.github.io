+++
title = "On Fourier Transforms"
date = 2026-04-03
description = "An intuition for why decomposing signals into frequencies is such a powerful idea."

[taxonomies]
tags = ["math", "signal-processing"]
+++

The Fourier transform is one of those ideas that, once you understand it, you start seeing everywhere. It shows up in signal processing, quantum mechanics, image compression, solving differential equations, and even in how your ear works.

The core claim is simple: **any sufficiently well-behaved function can be written as a sum of sines and cosines.** That's it. The machinery is just bookkeeping for how to find those sines and cosines.

## The Intuition

Imagine you're given a recording of a chord played on a piano. The waveform looks like a mess — a jagged, complicated curve oscillating over time. But your ear doesn't hear a mess. It hears three distinct notes.

What your ear is doing, unconsciously and in real time, is a Fourier transform. It's decomposing the signal into its constituent frequencies and reporting them to you as separate sounds.

The Fourier transform does the same thing mathematically. Given a function $f(t)$ in the time domain, it produces a function $\hat{f}(\xi)$ in the frequency domain:

$$
\hat{f}(\xi) = \int_{-\infty}^{\infty} f(t)\, e^{-2\pi i \xi t}\, dt
$$

The value $\hat{f}(\xi)$ tells you how much of frequency $\xi$ is present in the original signal. Large $|\hat{f}(\xi)|$ means that frequency is prominent; zero means it's absent entirely.

## Why $e^{i\theta}$?

The complex exponential $e^{i\theta} = \cos\theta + i\sin\theta$ is the natural language for oscillation. When you multiply $f(t)$ by $e^{-2\pi i \xi t}$ and integrate, you're essentially asking: *how well does $f$ correlate with a pure oscillation at frequency $\xi$?*

If $f$ contains that frequency, the product will have a consistent phase and the integral accumulates. If it doesn't, the product oscillates and cancels out over the integration range. This is why the transform works — it's a correlation computation.

## A Simple Example

Consider a pure tone: $f(t) = \cos(2\pi \cdot 440 \cdot t)$, the note A4. Its Fourier transform is:

$$
\hat{f}(\xi) = \frac{1}{2}\left[\delta(\xi - 440) + \delta(\xi + 440)\right]
$$

Two spikes, at $\pm 440$ Hz, and nothing else. The transform has perfectly isolated the single frequency present in the signal.

## The Discrete Version

In practice, we work with sampled data. The **Discrete Fourier Transform** (DFT) operates on a finite sequence $x_0, x_1, \ldots, x_{N-1}$:

$$
X_k = \sum_{n=0}^{N-1} x_n \cdot e^{-2\pi i k n / N}
$$

Computing this naively takes $O(N^2)$ operations. The **Fast Fourier Transform** (FFT) exploits the symmetry of the complex exponentials to do it in $O(N \log N)$ — a difference that makes real-time audio processing possible.

```python
import numpy as np

# A signal: sum of 440 Hz and 880 Hz tones
t = np.linspace(0, 1, 44100, endpoint=False)
signal = np.sin(2 * np.pi * 440 * t) + 0.5 * np.sin(2 * np.pi * 880 * t)

# Compute the FFT
spectrum = np.fft.rfft(signal)
frequencies = np.fft.rfftfreq(len(signal), d=1/44100)

# The two peaks will appear at 440 and 880 Hz
peaks = frequencies[np.argsort(np.abs(spectrum))[-2:]]
print(peaks)  # [440. 880.]
```

## What Makes It Useful

The Fourier transform turns *convolution* in the time domain into *multiplication* in the frequency domain. Convolution is the operation that describes filtering, blurring, and many physical processes — and it's expensive. Multiplication is cheap.

This is why image blurring can be done in the frequency domain: transform the image, multiply pointwise by the filter's transform, invert. For large images, this is dramatically faster than direct convolution.

---

There's more to say — the uncertainty principle, Parseval's theorem, the connection to the Laplace transform — but the core idea is enough to get started. Frequencies are a natural coordinate system for oscillatory phenomena, and the Fourier transform is the map between that coordinate system and the one we usually live in.
