## memtrain

### About memtrain

See the main [Github page](https://github.com/iandorsey00/memtrain/).

### Supported platforms

* Windows Subsystem for Linux
* Linux

### Goals and key concepts

#### Cue and response pairs

The objective of memtrain is to help the user learn by memorizing a response to a certain cues.

* **Cues** can be thought of what's on the front of a flashcard. It can also be a question on a test, for example. It's what we want to invoke something that we've memorized. It can also be a vocabulary word, but for reasons we'll see below, definitions are actually better cues for memtrain.
* **Responses** are what we want to think of when we see an associated cue. Once we've trained ourselves to produce a correct response to a cue, memorization is complete.

One simple way to learn is by using flashcards or even covering up the response on a vocabulary list and keep trying to recite the response correctly until it becomes second nature. Through enough repetition, even complicated concepts or a large number of concepts can be memorized. But this is often a frustrating and slow process if there are too many things to learn.

#### Levels of learning

memtrain tries to process less frustrating by letting the user gradually become familiar with the desired response.

| Level | Short description | Longer description |
|:-----:|:-----------------:|:------------------:|
| 1     | Multiple-choice questions | At the first stage of familiarity, the user can pick out the correct choice from a list of responses. |
| 2     | Typing with a hint | At this stage, the user can produce the correct response with a hint. |
| 3     | Typing without a hint | At this stage, the user can produce the correct answer without a hint, and has mastered the response to the cue. |

The higher the level, the deeper the knowledge of the response. It requires a deeper understanding to pass a written exam, for example, than a multiple-choice exam.

### Installation and setup

Clone the Github repository, and run the program by executing (for example):

```
$ python3 memtrain -h
```

Installation may be supported in a future release.

### memtrain CSV files

Let's say you would like to learn to be able to tell rights from lefts. Such a CSV file in memtrain would look like this.

| Column A | Column B |
|:--------:|:--------:|
| Lefts and Rights | |
| Settings: !level1, !level2, nquestions=25 | |
| Cue | Response |
| [x]------- | Left |
| -------[x] | Right |


