## memtrain

### About memtrain

It can be most simply described as a flashcard program that runs using user-created CSV files. See the main [Github page](https://github.com/iandorsey00/memtrain/).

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
|-------|-------------------|--------------------|
| 1     | Multiple-choice questions | At the first stage of familiarity, the user can pick out the correct choice from a list of responses. |
| 2     | Typing with a hint | At this stage, the user can produce the correct response with a hint. |
| 3     | Typing without a hint | At this stage, the user can produce the correct answer without a hint, and has mastered the response to the cue. The response becomes second-nature. |

The higher the level, the deeper the knowledge of the response. It requires a deeper understanding to pass a written exam, for example, than a multiple-choice exam.

### Who should use memtrain?

memtrain is better for learning responses (i.e., the rear side of flashcards) that are short. It also tries to keep things simple, decides whether or not the users got the response wrong. In cases in which this is a bad fit for the user, [Anki](https://apps.ankiweb.net/) may be a good choice.

### Installation and setup

Clone the Github repository, and run the program by executing (for example):

```
$ python3 memtrain -h
```

Installation may be supported in a future release.

### memtrain CSV files

memtrain works by reading from simple and easy-to-customize CSV files, which can be managed as the user wishes.

#### A simple example

Let's say you would like to learn to be able to tell rights from lefts. Such a CSV file in memtrain would look like this.

| Column A | Column B |
|----------|----------|
| Lefts and Rights | |
| Settings: !level1, !level2, nquestions=25 | |
| Cue | Response |
| [x]------- | Left |
| -------[x] | Right |

There are multiple types of rows in memtrain CSVs.

1. Rows that have only one column of data.
   1a. The title row. It does not begin with "Settings:". It is mandatory.
   1b. The settings row. It becomes with "Settings:" (the case doesn't matter, and white space doesn't matter either).
2. Rows with multiple columns of data.
   2a. The row that contains "cue" and "response" is the header row.
   2b. Rows below the header row are data rows.

In the settings row, the boolean settings `level1` and `level2` is disabled, so this CSV only allows `level3` (see **Levels of learning** above). Levels 1 and 2 should be disabled if there are less than four responses in a CSV. `nquestions` control the number of times the user is tested on a question.

This is an example of what a training session would look like with this CSV:

```
$ python3 memtrain ~/left-and-right.csv 
memtrain 0.1a                                                            Level 3

Left and Right                                                          Cue 1/25

      [x]-------

Enter response: 
```

The title is displayed for each cue, as well as the program name, version, and level. At the bottom, the user is prompted for a response. You could enter "`Left`," of course, which is the correct answer. But you may also enter "`left`" (case doesn't matter for correctness) and even "`l`", since the `alias` setting is enabled by default.

After the first cue, the screen is cleared and looks like this:

```
Correct.

memtrain 0.1a                                                            Level 3

Left and Right                                                          Cue 2/25
Correct so far                                                      1/1 (100.0%)

      -------[x]

Enter response: 
```

memtrain now displays whether or not you got the first answer correct on the first line. If it is incorrect, the correct answer is given.

#### A more complex example

| Column A | Column B | Column C | Column D | Column E |
|----------|----------|----------|----------|----------|
| Animals | |
| Cue | Response | Hint | Mtag | Tag |
| {{}} make milk. | Cows | Mooo | plural | Ungulates |
| You can ride on a {{}}. | horse | Neigh | non-plural | Ungulates |
| {{}} can fly. | Birds | Tweet | plural | Aves |
| A {{}} is green and lives close to the water. | frog | Ribbet | non-plural | Amphibians |
| {{}} swim in the ocean. | Fishes | They swim | plural | Fishes |
| A {{}} also swims in the ocean and can be dangerous. | shark | Dorsal fin | non-plural | Fishes |
| {{}} are smaller than lions, not dangerous, and domesticated. | Cats | Meow | plural | Felidae |
| This animal can be dangerous. It is a large carnivore often seen in zoos. | Lion | Roar | non-plural | Felidae |

You'll notice the following things about this CSV:

1. There is no settings line. It is optional.
2. There are two more columns: "Mtag" and "Tag." 
   * "Mtag" is used for creating pools of multiple-choice responses. For the spreadsheet above, if the response is plural, only plural choices will be offered because all plural response have "plural" mtags and all non-plural responses have "non-plural" mtags.
   * "Tag" is used to be able to quiz yourself on subsets of cues; you can, for example, run `$ python3 memtrain -t Felidae ~/animals.csv` to be tested only on the last two cues. (However, Level 1 will not work properly for that tag, because there are less than four cues for that tag.)
   * "Hint" is used in Level 2. The hint is displayed below the cue, making it easier for the user to type the correct response.
3. There are `{{}}` where the responses should be. This is how you tell memtrain where the response goes incomplete sentences. Currently, they are replaced with blanks `_________` when the program runs.

#### Examples of execution by levels

With the spreadsheet above, you would see the following when the program executes.
