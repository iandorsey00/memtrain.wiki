## memtrain

### About memtrain

It can be most simply described as a memory training program that runs using user-created CSV files. See the main [Github page](https://github.com/iandorsey00/memtrain/).

### Important links

* [Setup and installation](setup-and-installation): You may want to read this first
* [GUI](gui)

### What you should know regarding memory techniques

This program itself emphasizes memory through practice and repetition, but you should also be aware of certain memory techniques that can make memorization much, much faster than practice alone, including the [major system](https://en.wikipedia.org/wiki/Mnemonic_major_system) for coding numbers to words, [linking](https://en.wikipedia.org/wiki/Mnemonic_link_system) for lists and sequences, the [method of loci](https://en.wikipedia.org/wiki/Method_of_loci), etc. (a full discussion is beyond the scope of this documentation). You can also use these techniques in conjunction with memtrain.

I also recommend [The Memory Book](https://www.goodreads.com/book/show/349426.The_Memory_Book) by Harry Lorayne & Jerry Lucas.

### Goals and key concepts

#### Cue and response pairs

The objective of memtrain is to help the user learn by memorizing a response to a certain cues.

* **Cues** can be thought of what's on the front of a flashcard. It can also be a question on a test, for example. It's what we want to invoke something that we've memorized. It can also be a vocabulary word, but for reasons we'll see below, definitions are actually better cues for memtrain.
* **Responses** are what we want to think of when we see an associated cue. Once we've trained ourselves to produce a correct response to a cue, memorization is complete.

One simple way to learn is by using flashcards or even covering up the response on a vocabulary list and keep trying to recite the response correctly until it becomes second nature. Through enough repetition, even complicated concepts or a large number of concepts can be memorized. But this is often a frustrating and slow process if there are too many things to learn.

#### Levels of learning

memtrain tries to make the learning process less frustrating by letting the user gradually become familiar with the desired response.

| Level | Short description | Longer description |
|-------|-------------------|--------------------|
| 1     | Multiple-choice questions | At the first stage of familiarity, the user can pick out the correct choice from a list of responses. The user is becoming familiar with the correct response, but it is not second nature yet, and mastery has not yet been attained. |
| 2     | Recitation with a hint | At this stage, the user can produce the correct response with a hint. |
| 3     | Recitation without a hint | At this stage, the user can produce the correct answer without a hint, and has mastered the response to the cue. The response becomes second-nature. |

The higher the level, the deeper the knowledge of the response. It requires a deeper understanding to pass a written exam, for example, than a multiple-choice exam.

### Who should use memtrain?

memtrain is better for learning responses (i.e., the rear side of flashcards) that are short. It also tries to keep things simple, decides whether or not the users got the response wrong. In cases in which this is a bad fit for the user, [Anki](https://apps.ankiweb.net/) may be a good choice.

### Understanding memtrain

The content below is designed to give users a relatively low-level understanding of memtrain itself. For setup and installation, see [Setup and installation](setup-and-installation). For information about the GUI, see [GUI](gui).

#### memtrain CSV files

memtrain works by reading from simple and easy-to-customize CSV files, which can be managed as the user wishes.

##### A simple example

Let's say you would like to learn to be able to tell rights from lefts. Such a CSV file in memtrain would look like this.

| Column A | Column B | Column C |
|----------|----------|----------|
| Lefts and Rights | | |
| Settings: !level1, !level2, nquestions=25 | | |
| Cue | Response | Synonym |
| [x]------- | Left | l |
| -------[x] | Right | r |

There are multiple types of rows in memtrain CSVs.

1. Rows that have only one column of data.
   1a. The title row. It does not begin with "Settings:". It is mandatory.
   1b. The settings row. It becomes with "Settings:" (the case doesn't matter, and white space doesn't matter either).
2. Rows with multiple columns of data.
   2a. The row that contains "cue" and "response" is the header row.
   2b. Rows below the header row are data rows.

In the settings row, the boolean settings `level1` and `level2` is disabled, so this CSV only allows `level3` (see [Levels of learning](#levels-of-learning) above). Levels 1 and 2 should be disabled if there are less than four responses in a CSV. `nquestions` control the number of times the user is tested on a question.

This is an example of what a training session would look like with this CSV:

```
$ python3 memtrain ~/left-and-right.csv 
memtrain 0.2a                                                            Level 3

Lefts and Rights                                                   Response 1/25

      [x]-------

Enter response: 
```

The title is displayed for each cue, as well as the program name, version, and level. At the bottom, the user is prompted for a response. You could enter "`Left`," of course, which is the correct answer. But you may also enter "`left`" (case doesn't matter for correctness) and even "`l`", since "`l`" is a synonym for "Left." See [Synonyms: User-defined equivalent responses](#synonyms-user-defined-equivalent-responses).

After the first cue, the screen is cleared and looks like this:

```
Correct.
Other acceptable responses: l

memtrain 0.2a                                                            Level 3

Left and Right                                                          Cue 2/25
Correct so far                                                      1/1 (100.0%)

      -------[x]

Enter response: 
```

memtrain now displays whether or not you got the first answer correct on the first line. If it is incorrect, the correct answer is given.

##### A more complex example

| Column A | Column B | Column C | Column D |
|----------|----------|----------|----------|
| Animals | |
| Cue | Response | Hint | Tag |
| {{}} make milk. | Cows | Mooo | Ungulates |
| You can ride on a {{}}. | horse | Neigh | Ungulates |
| {{}} can fly. | Birds | Tweet | plural | Aves |
| A {{}} is green and lives close to the water. | frog | Ribbet | Amphibians |
| {{}} swim in the ocean. | Fish | They swim | Fishes |
| A {{}} also swims in the ocean and can be dangerous. | shark | Dorsal fin | Fishes |
| {{}} are smaller than lions, not dangerous, and domesticated. | Cats | Meow | Felidae |
| This land animal can be dangerous. It is a large carnivore often seen in zoos. | Lion | Roar | Felidae |

You'll notice the following things about this CSV:

1. There is no settings line. It is optional.
2. There are two more columns: "Hint" and "Tag." 
   * "Tag" is used to be able to quiz yourself on subsets of cues; you can, for example, run `$ python3 memtrain -t Felidae ~/animals.csv` to be tested only on the last two cues. (However, Level 1 will not work properly for that tag, because there are less than four cues for that tag.)
   * "Hint" is used in Level 2. The hint is displayed below the cue, making it easier for the user to type the correct response.
3. There are `{{}}` where the responses should be. This is how you tell memtrain where the response goes incomplete sentences. Currently, they are replaced with blanks `_________` when the program runs.

memtrain makes it easy to solve problems related to multiple choice questions. It automatically detects the plurality of word and only displays multiple choices of the same plurality to make the answer less obvious. memtrain gets around that by always given each potential response an initial capital letter, so that the answer won't be obvious due to capitalization.

##### Multiple-choice questions and mtags

By default, memtrain selects multiple choices at random for Level 1 in the following way. There are three types of pools, from which there is the potential of running out of choices and depleting the category. From highest preference to lowest:

1. It selects multiple choices from the pool of responses with the same Mtag.
2. It selects multiple choices from the pool of responses with the same plurality.
3. It selects multiple choices from the pool of responses with opposite plurality.

For example, let's say we have a CSV regarding traffic signals.

| Column A | Column B | ... | Column *N* |
|----------|----------|-----|------------|
| Traffic signals | |
| Cue | Response | ... | Mtag |
| ... | |
| This means stop. | Red | ... | Light color |
| This means caution. | Yellow | ... | Light color |
| This means go. | Green | ... | Light color |

In the example above, when one of the three cues above are shown, the three responses with the mtag "Light color" will be given preference when generating multiple choices to ensure the multiple choices are related to the question. Multiple mtag columns are allowed, but all placements for a cue will be assigned the same mtag; Mtag 1, ..., Mtag *N* columns will be ignored. See [Multiple responses and placements](#multiple-responses-and-placements).

##### Synonyms: User-defined equivalent responses

In some cases, there may be acceptable input for a response that means the same thing as the response. You might also want that input considered correct. For example, you may want an abbreviation also marked correct.

In this case, we would use a synonym. Consider the following CSV:

| Column A | Column B | Column C |
|----------|----------|----------|
| Network Protocols | |
| Cue | Response | Synonym |
| ... | |
| An application-layer protocol for transmitting hypermedia documents, such as HTML. | Hypertext Transfer Protocol | HTTP |

For the cue shown above, either "Hypertext Transfer Protocol" or "HTTP" would be considered correct, with "Hypertext Transfer Protocol" being considered the default response. If a synonym is entered, the default response and other synonyms (if any) are shown above the next question; if a default response is entered, its synonyms (if any) are displayed above the next question. Multiple synonyms are allowed, you may have any number of columns named "Synonym."

If you use synonyms for abbreviations, it's recommended that you are consistent with keeping expanded versions in one column and abbreviations, acronyms, etc. in another. If you were to have "Hypertext Transfer Protocol" as one response and "HTTP" as another, for example, they will be treated as different responses in memtrain, and a question might have one choice for "Hypertext Transfer Protocol" and another for "HTTP." Unfortunately, only one of them would be considered correct. For the same reason, you might wish to use only one word for responses per meaning/word sense in a CSV, using synonym columns as necessary.

##### Multiple responses and placements

In cases for which responses can't be placed into multiple cues, it's possible to have multiple responses for a cue. In order to create a second response for a cue, create a CSV column named "Response 2." You can also create a "Response 3" column for a third response. The number in front of "Response" is referred to as the *placement*; the "Response" column has an implied placement of 1. A column titled "Response 1" would be ignored. Also, columns with placements higher than 3 will be ignored. There can only be one response column for each placement. A placement, however, can have multiple synonyms. See below.

Placements also apply to synonyms and hints. Once you've created a "Response 2" column, you are able to create any number of "Synonym 2" and "Hint 2" columns; they will all be associated with the "Response 2" column. The same goes with "Response 3."

Let's look at an example.

| Column A | Column B | Column C | ... | Column *N* | Column *N + 1* |
|----------|----------|----------|-----|------------|----------------|
| IT Security | |
| Cue | Response | Response 2 | ... | Hint | Hint 2 |
| ... | |
| {{1}} tend to work as a basic ACL filter. {{2}} are a deeper inspection firewall time that analyzes traffic patterns and data flows. | Stateless firewalls | Stateful firewalls | ... | Doesn't have something | Has something |

Above, there will be two question interfaces for each of the two responses.

The question interface for placement 1 will be as follows:

```
memtrain 0.2a                                                            Level 2

IT Security                                                       Response  2/37
Correct so far                                                     1/36 (100.0%)

      ___(1)___ tend to work as a basic ACL filter. _________ are a deeper
      inspection firewall time that analyzes traffic patterns and data flows.

Hint: Doesn't have something

Enter response: 
```

The question interface for placement 2 will be as follows:

```
memtrain 0.2a                                                            Level 2

IT Security                                                       Response 37/37
Correct so far                                                    36/36 (100.0%)

      _________ tend to work as a basic ACL filter. ___(2)___ are a deeper
      inspection firewall time that analyzes traffic patterns and data flows.

Hint: Has something

Enter response: 
```

In each situation, you would give the response associated with the blank with the placement inside. Numbers only appear in blanks that have multiple responses (in a correct configuration). Otherwise, blanks would not have any numbers. Multiple blanks with no numbers (or the same number) will have the same responses for all of them.

##### Examples of execution by levels

With the spreadsheet above, you would see the following when the program executes.

Level 1 (auto-generated multiple choice questions):

```
$ python3 memtrain ~/animals.csv
memtrain 0.1a                                                            Level 1

Animals                                                                  Cue 1/8

      This land animal can be dangerous. It is a large carnivore often seen in
      zoos.

a)    Shark
b)    Horse
c)    Lion
d)    Frog

Enter response: 
```

Enter the letter associated with the response.

Level 2 (recitation with a user-defined hint):

```
$ python3 memtrain --level 2 ~/animals.csv
memtrain 0.1a                                                            Level 2

Animals                                                                  Cue 1/8

      _________ make milk.

Hint: Mooo

Enter response: 
```

Level 3 (recitation without help):

```
$ python3 memtrain --level 3 ~/animals.csv
memtrain 0.1a                                                            Level 3

Animals                                                                  Cue 1/8

      You can ride on a _________.

Enter response: 
```

Enter the response for Levels 2 and 3. When determining correctness of user input, case, hyphens, and whitespace are disregarded. For the response "Brute-force attack," for example, "BRUTE-FORCE ATTACK" and "bruteforceattack" would both be considered correct.

#### Command line usage

```
usage: memtrain [-h] [-t TAGS] [-l LEVEL] [-n NQUESTIONS] csvfile

A program for better memory training

positional arguments:
  csvfile               The CSV file to load

optional arguments:
  -h, --help            show this help message and exit
  -t TAGS, --tags TAGS  Study these tags only
  -l LEVEL, --level LEVEL
                        Specify which level to study
  -n NQUESTIONS, --nquestions NQUESTIONS
                        Set the number of questions for this session
```

Examples:

```
$ python3 memtrain --tags 2,3,4,5 --level 2 ~/biology.csv
```
```
$ python3 memtrain --tags 2.1,2.2,2.3 --level 1 --n-questions 40 ~/cbest.csv
$ python3 memtrain -t 2.1,2.2,2.3 -l 1 -n 40 ~/cbest.csv
```

Settings specified in CSV files will be overridden by command line settings if they are specified, except for level settings. If a level is disabled in the CSV, it will not run with `-l` or `--level` switches either.

#### Options

| Option | Type | Corresponding command line switches | Default value | Description |
|--------|------|-------------------------------------|---------------|-------------|
| `level1` | Boolean | `-l`, `--level` | True | For Levels 1 through 3, the lowest level available will be executed in the CSV unless explicitly specified with a command line switch. |
| `level2` | Boolean | `-l`, `--level` | True | See above. |
| `level3` | Boolean | `-l`, `--level` | True | See above. |
| `nquestions` | Integer | `-n`, `--n-questions` | _The number of questions on the spreadsheet, specified explicitly with `0`_ | Controls the number of questions tested. If greater than the number of questions in the CSV, the questions are duplicated and then added at random until `n-questions` is reached. If less than the number of questions in the CSV, a subset of questions will be selected at random until `n-questions` is reached. If it is zero, it will be equal to the number questions on the spreadsheet. |

#### Option types and controlling options on CSV settings rows

Options are not whitespace or case sensitive. Settings lines in CSVs must start with "settings:" or "Settings:". Following that, separate settings with a comma `,`.

| Option type | Controlling on the CSV settings row |
|-------------|-------------------------------------|
| Boolean | To enable a boolean, just specify its option. To disable a boolean, prefix it with a bang `!`. |
| Integer | To specify an integer, specify the option, then add equals sign `=` followed by the integer value of the option. |

##### Example settings rows

* `Settings: !level1, !level2, nquestions=25`
* `settings:!level3

#### Types of lines in CSV files

* **The title row.** The first line of the CSV. The title of the CSV will be specified in the first column of this row. It is mandatory. It must not start with "settings:", regardless of case.
* **The settings row.** The second line of the CSV. It must start with "settings:" regardless of case. Options follow it, delimited by commas. Since all options must be in the first column of this row, it's also necessary to escape the commas in the column by enclosing it in quotes in the CSV file. This line not case or whitespace-sensitive.
* **The column header row.** If there is a settings row, it is the third line of the CSV, otherwise it is the second. It has one column that is "Cue" and another column that is response "Response"; these two must be unique. It may also have zero or more of the following columns zero or more times each: "Hint", "Mtag", and "Tag." This column specifies the column indices of the data rows. This row is not case sensitive.
* **Data rows.** These rows to contain the data for each question as defined by the column header row.

#### Column definitions in CSV files for the column header row

| Column name | Number of times permitted to appear in the column header row | Description |
|-------------|--------------------------------------------------------------|-------------|
| Cue | Exactly 1 | Displayed when prompting the user for a response. It optionally contains `{{}}` which specifies where the response should be. By default, this is replaced with a blank `________` when prompting the user. For multiple responses, use `{{1}}`, `{{2}}`, and `{{3}}` instead. See [Placements greater than 1](#placements-greater-than-1) below and [Multiple responses and placements](#multiple-responses-and-placements). |
| Response | Exactly 1 | A response to the cue to be memorized and mastered. It's recommended that responses in memtrain be relatively short. Associated with the cue placeholder `{{}}` (if there is one response) or `{{1}}` (if there are multiple responses). |
| Synonym | Zero or more times | Other acceptable user input associated with the response. |
| Hint | Zero or more times | Displayed underneath cues during Level 2 to aid the user with reciting the response. |
| Mtag | Zero or more times | Tags used for the purpose of creating useful pools of multiple choice questions for Level 1. If specified, only choices with the same mtag(s) will be offered during Level 1 training. |
| Tag | Zero or more times | Tags used for the purpose of determining what cues will be used for training in a particular session. |
| _User defined_ | Zero or more times | The user may include any number of columns not listed above for their own purposes, but they will be ignored by memtrain. |

###### Placements greater than 1

| Column name | Number of times permitted to appear in the column header row | Description |
|-------------|--------------------------------------------------------------|-------------|
| Response 2 | At most once | A second response for a cue, associated with the cue placeholder `{{2}}` |
| Synonym 2 | Zero or more times | Other acceptable user input associated with Response 2. |
| Hint 2 | Zero or more times | A hint associated with Response 2 to be displayed during Level 2. |
| Response 3 | At most once | A third response for a cue, associated with the cue placeholder `{{3}}` |
| Synonym 3 | Zero or more times | Other acceptable user input associated with Response 3. |
| Hint 3 | Zero or more times | A hint associated with Response 3 to be displayed during Level 2. |

Placements don't apply to tags and mtags. Columns named "Mtag 2" or "Tag 2" would be treated as user-defined columns and ignored.

##### Behavior of Hint, Mtag, and Tag by number of times appearing in column header row

###### Hint

| Frequency | Behavior |
|-----------|----------|
| Zero times | No hints will be provided in Level 2, making Level 2 exactly the same as Level 3. For this reason, it's recommended to disable Level 2 in the settings row of the CSV if there are no hints: `!level2`. |
| One time | One hint will be provided in Level 2. |
| _n_ times | _n_ hints will be provided in Level 2. |

###### Mtag

| Frequency | Behavior |
|-----------|----------|
| Zero times | All responses are potential candidates for inclusion in all multiple-choice questions. |
| One time | For each cue, only responses with the same mtag will be considered as potential candidates for inclusion in all multiple-choice questions. |
| _n_ times | For each cue, responses of any of its mtags will be considered as potential candidates for inclusion in all multiple-choice questions. |

###### Tag

| Frequency | Behavior |
|-----------|----------|
| Zero times | The `-t` or `--tag` command line switch may not be used to specify a subset of cues for training. |
| One time | This cue will appear if its tag is specified with the `-t` or `--tag` command line switch. |
| _n_ times | This cue will appear if any of its tag is specified with the `-t` or `--tag` command line switch. |

#### Training behavior by level

| Level | Behavior |
|-------|----------|
| 1 | A cue is displayed, and the user is prompted with automatically generated multiple-choice questions. |
| 2 | A cue is displayed, and the user is prompted to enter the exact answer with a hint. |
| 3 | A cue is displayed, and the user is prompted to enter the exact answer without a hint. |

#### Usage example

For simple CSVs, consider increasing `nquestions` and disabling Level 1 and possibly Level 2. Use the following settings line:

```
Settings: !level1, !level2, nquestions=25
```

Synonyms composed of a single letter may be useful for small CSVs for which the user wants to learn quick responses.

For more complex CSVs, the default options might suffice, and a settings line won't be needed. In this case, Level 1 training will occur by default. Once mastery of Level 1 is achieved, use the `-l 2` switch to switch to level 2. They can do the same for Level 2.

#### After a training session

Once a training session is complete, the total number of cues, number of cues with correct responses, the percentage of cues with correct responses, and the average response time is displayed. If any responses were given incorrect input, they will also appear. An example appears below.

```
Correct.

memtrain 0.1a                                                            Level 3

Animals

Training session complete.

Correct: 8/8 (100.0%)
Average response time: 0:00:02.953363
```

#### Potential issues

1. **During Level 1 training, there is an error regarding pop from empty list or some multiple choices are identical.** If there aren't enough mtag candidates for a multiple-choice question, memtrain will attempt to select a candidate with any mtag. But it could be there are simply not enough cues for Level 1 multiple-choice training to make sense. Try to have at least four responses for a given mtag. If there are not enough cues in your CSV, consider disabling Level 1. If identical multiple choices appear due to insufficient candidates, they won't be the correct answer.

2. **memtrain can't read my CSV file or a byte from it.** In Python, the [`csv`](https://docs.python.org/3/library/csv.html) module expects a UTF-8 CSV file by default. You should convert the encoding for your CSV to UTF-8. I get this error sometimes when I use Microsoft Excel to create a CSV file, and it contains an emdash –.