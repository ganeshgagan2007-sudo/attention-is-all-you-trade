# Week 3: RNNs and Attention
### No One Is Watching

> **TVA case file:** Timeline: outside all of them. The Watcher's archive. One visitor, already gone.

The archive is dark..., screen is still on, it's full of green static.

The Watcher is lying on the floor in front of it, bleeding. His eyes have been taken away.

> **The Watcher:** "Variant? Are you there? I can't see anymore."

Someone got here before you. Every tape is still on its shelf. There is blood on the Watcher's face, but with someone else's fingerprints.

> **The Watcher:** "He didn't need the tapes. Everything I ever watched was in my eyes, so he took those. He didn't hurry."

He broke the rules once, for you. This time there's nothing he can do.

He drags himself to the bottom shelf. He runs his thumb over labels he can't read, leaving blood on each one, until he finds a tape without one. He puts it in the machine. It takes him three tries.

> **The Watcher:** "I never knew what to write on this one. Start here, then go through the rest in order."

> **The Watcher:** "I always watched people who couldn't see me. Now you're the one watching. Write down what you see."

> **The Watcher:** "Keep watching. All the way to the..."

*The screen cuts to black.*

---

**Spoiler warning:** this week's story gives away parts of *Avengers: Doomsday*. It also borrows from *What If...?* and the comic *Original Sin*.

## Setup

Same venv as before. First pull Week 3 into your branch (root README, *Every week after that*), then from the repo root:

```bash
source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

Pick `.venv` as the kernel, same as last week. You don't need a GPU. Training takes a few minutes per notebook.

## What to do (in order)

1. **`01_rnn_basics.ipynb`**, *Mission 1: The Tape With No Label.* Your first two RNNs. One keeps a running total, the other learns a code. *(Core)*
2. **`02_rnn_attention.ipynb`**, *Mission 2: The Incursion.* An RNN that needs the future as well as the past, then attention. Before Task 3, watch Andrew Ng explain attention, in [part 1](https://www.youtube.com/watch?v=SysgYptB198) (10 minutes) and [part 2](https://www.youtube.com/watch?v=quoGRI-1l0A) (12 minutes). *(Core)*

Fill in the `TODO`s, then uncomment the `train()` line at the end of each task.

**The notebooks ask you a few questions. Write your answers down. You'll need them in Week 4.**

Before you push, **Restart + Run All** on each notebook (root README, *Save your work*).

## Bonus *(Optional)*

**[`LSTM_Assignment.ipynb`](bonus/LSTM_Assignment.ipynb)**: an LSTM is an RNN with a better memory. Teach one to add, first with numbers, then with text. Do it after both missions, and run `pip install keras scikit-learn` first. Week 4 doesn't need it.

## Stuck?

| Topic | Open this |
|---|---|
| Neural networks, from zero | [3Blue1Brown's playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) |
| RNNs | [Michael Phi's illustrated guide](https://www.youtube.com/watch?v=LHXXI4-IEns), [`nn.RNN` docs](https://docs.pytorch.org/docs/stable/generated/torch.nn.RNN.html) |
| Encoder-decoders, if the attention videos lose you | [Andrew Ng's video](https://www.youtube.com/watch?v=_i3aqgKVNQI) |
| LSTMs | [Michael Phi's illustrated guide](https://www.youtube.com/watch?v=8HyCNIVRbSU), [Harvard's notebook](https://harvard-iacs.github.io/2021-CS109B/lectures/lecture21/notebook/) |

---

*The screen is still black. Open [`01_rnn_basics.ipynb`](01_rnn_basics.ipynb).*
