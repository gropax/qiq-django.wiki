## Notes

### Show note information
Show all information about the note selected by its id. Show all metadata as well as content. Similar to TaskWarrior's `info` command.
```zsh
$ qiq note 123 info
Name       Value
ID         123
User       gropax
Project    prog.py
Entered    2016-07-05 13:19:20 (6w)
Fresh      False
Sources    43,56,59 
Refered by 134
Rank       7
Content

    Il était une fois un petit chaton, ...
    ......................................
```

### Create Note
Create a new note.
```zsh
$ qiq note new -i             # Create in text editor
$ qiq note new -f myfile.txt  # Create from file
$ qiq note new                # Read from stdin
```
