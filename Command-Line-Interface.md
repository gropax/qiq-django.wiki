## Notes


### Create Note

It's possible to create a new note from several sources:
```zsh
$ qiq note new                # Edit note in default text editor
$ qiq note new -e 'vim %'     # Edit note in text editor using given command str
$ qiq note new -f mynote.txt  # Create note from file
```
Project can be specified using the `-p --project` option. To create the note
without project use the option `-P --no-project`. If the given project doesn't
exist, the command will fail. To create the project as well use the option `-c
--create-project`.
```zsh
$ qiq note new -p my.project
(open editor)
Created note 123 in my.project

$ qiq note new -P
(open editor)
Created note 123

$ qiq note new -p not.exist
The project `not.exist` doesn't exist

$ qiq note new -p not.exist -c
(open editor)
Created note 123 in not.exist
```
If the project is not provided, it will be prompted before editing the note. If
the answer is empty the note won't be attached to a project.
```zsh
$ qiq note new
>>> Select project: my.project<enter>
(open editor)
Created note 123 in my.project

$ qiq note new
>>> Select project: <enter>
(open editor)
Created note 123
```
The interactive project selection should provide autocompletion.


### Show note information
Show all information about a note selected by its ID. Show all metadata as well as content. Similar to TaskWarrior's `info` command.
```zsh
$ qiq note info 123
Name           Value
ID             123
User           gropax
Project        prog.py
Created        2016-07-05 13:19:20 (6w)
Fresh          False
Previous notes 43,56,59 
Next notes     134
Rank           7
Content

    Il était une fois un petit chaton, ...
    ......................................
```

### Get note field value
Fetch particular information about a note selected by its ID. Could be useful for programmatic
applications.
```zsh
$ qiq note get 123 project
prog.py

$ qiq note get 123 project.id
13
```

### Delete note
Delete the notes selected by filters.
```zsh
# Delete all notes whose IDs are 2, 5 or 15, belongs to my.project and are not
# fresh
$ qiq note delete 2,5,15 @my.project -FRESH
Deleted 2 notes
```
The command fail if the selection is empty.
```zsh
$ qiq note delete 2,5,15 @my.project -FRESH
The selection is empty.
```

### List notes
List all the notes selected by filters
```zsh
$ qiq note list @my.project -FRESH
...
```
The command fail if the selection is empty.
```zsh
$ qiq note list @my.project -FRESH
The selection is empty.
```

### Merge notes
Create a new note by merging in a text editor the content of several other
existing notes selected by filters. The new note will keep a reference to the
'previous' ones. Its rank will be the sum of the ranks of the previous notes.
The new note is `fresh` and the previous notes no longer are.
```zsh
$ qiq note merge @my.project +FRESH
(open editor)
Created note 123
```
The command fail if the selection is empty.
```zsh
$ qiq note merge @my.project +FRESH
The selection is empty.
```
