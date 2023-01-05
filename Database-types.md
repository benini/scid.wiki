Chess games can be permanently stored in different ways.
This section describes the database types available in scid.

### [PGN file](http://www.saremba.de/chessgml/standards/pgn/pgn-complete.htm)
A PGN (Portable Game Notation) file is the most common way to encode games into a single file.
As implied by its name, its best feature is its portability.
It is just a single text file and it is not only possible to read it with every chess software, but also with a simple text editor.
The drawback is its poor performance. Parsing a text file is slow and it is not possible to update a game without also rewriting all the subsequent ones.
In scid, to improve the search speed, all the games contained in a PGN file are loaded into memory and particular cared was dedicated to:
- correctness: when a PGN file is open, all the games are recreated. If there are anomalities, or illegal moves, they are reported to the user.
- portability: many chess software add or remove newlines in the user's move comments. In scid the comments entered by the users are unaltered.
- reliability: rewriting many games is not only slow, but it also may lose all those games if a fault happens. To prevent that, a new version is instead appended to the end of the file, and all the other games, including the previous version, are left untouch.
It's all transparent to the user, who only sees the latest version of a game. It is possible to compact the database to recover space or before using it with other programs.


### [SCID5 database](https://github.com/benini/scid/wiki/Database-codec:-SCID5) [TODO]
This is the highest performant database available. Both in terms of speed and minimum compressed size.

### SCID4 database [TODO]
