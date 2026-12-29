# Philosophers

The dining philosophers problem in C, with threads and mutexes. It is a project from 1337, the 42 school in Morocco.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/table-dark.svg"><img src="assets/table-light.svg" width="100%" alt="Five philosophers around a table with five forks. On the right, a timeline of who eats, sleeps and thinks."></picture>

This is a replay of the first 2.4 seconds of a real run, `./philo 5 800 200 200 7`, in slow motion.

## The problem

Philosophers sit around a table. There is one fork between each pair of neighbours, and a philosopher needs two forks to eat. After eating they sleep, then think, then try to eat again. If one of them waits too long for a meal, they die and the program stops.

The program has to share the forks so that nobody gets stuck, and notice a death right away.

## Run it

You need `make` and a C compiler.

```sh
git clone https://github.com/Mr-Crazy8/Philosophers.git
cd Philosophers/philo
make
./philo 5 800 200 200 7
```

| Argument | Meaning | In the example |
| :-- | :-- | :-- |
| 1 | Number of philosophers, and of forks | 5 |
| 2 | Time to die: the longest wait from one meal to the next, in ms | 800 |
| 3 | Time to eat, in ms | 200 |
| 4 | Time to sleep, in ms | 200 |
| 5 | Optional: stop when everyone has eaten this many times | 7 |

All arguments must be whole numbers above 0. Otherwise the program prints `parsing error`.

## What it prints

Each line has the time in ms, the philosopher's number, and what they do. With 310 ms to live, 200 ms to eat and 100 ms to sleep, four philosophers can't all eat in time:

```console
$ ./philo 4 310 200 100
1 4 is thinking
1 4 has taken a fork
1 4 has taken a fork
1 4 is eating
1 2 is thinking
1 2 has taken a fork
1 2 has taken a fork
1 2 is eating
101 3 is thinking
101 1 is thinking
201 4 is sleeping
201 2 is sleeping
201 3 has taken a fork
201 3 has taken a fork
201 1 has taken a fork
201 1 has taken a fork
201 1 is eating
201 3 is eating
301 4 is thinking
301 2 is thinking
312 2 died
```

Philosopher 2 last ate at 1 ms, so the limit ran out at 311 ms. The program reported it at 312 ms.

## How it works

- **Threads:** each philosopher is a thread. One more thread, the monitor, watches all of them.
- **Forks:** each fork is a mutex, so only one philosopher can hold it.
- **No deadlock:** if everyone took their left fork first, they could all hold one fork and wait forever. Here, neighbours start from opposite sides: philosophers 1, 3, 5 take the left fork first, and 2, 4, 6 take the right one.
- **Fair start:** philosophers 1, 3, 5 wait for half a meal before they begin, so the others can eat first.
- **Death:** the monitor checks every philosopher's last meal, then pauses for 1 ms and checks again. After a death, nothing else is printed.
- **Waiting:** a long sleep is cut into steps of 0.1 ms, so every thread notices quickly when the program has to stop.

With one philosopher there is only one fork, so they can never eat and they die.

<details>
<summary>Where to find things in the code</summary>

| File | What is inside |
| :-- | :-- |
| `philo.c` | `main`, starting the threads, checking for deaths and finished meals |
| `philo_utlis_0.c` | Reading and checking the arguments |
| `philo_utlis_1.c` | Creating the philosophers and forks, and giving each one two forks |
| `philo_utlis_2.c` | The monitor, printing, waiting, putting forks back |
| `philo_utlis_3.c` | Thinking, taking forks, eating, sleeping |
| `philo_utlis_4.c` | Cleaning up memory and mutexes, reading the clock |
| `philo_utlis_5.c` | The life of one philosopher |

</details>

Made by [Anas El Mendili](https://github.com/Mr-Crazy8).
