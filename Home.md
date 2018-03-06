Welcome to the textgame wiki!

Steps.

* Convert original .ODT file into github-flavoured markdown using [PANDOC](https://pandoc.org/).
* pandoc -f odt -t gfm [original text].odt --wrap=none > y2.md
* Correct minor conversion niggles such as the asterisk-ellipses and anchor span at the end of the document.
* Upload converted text for review to [@TEXT](https://github.com/charlierobson/textgame/wiki/@-Text) page.
* Text can be downloaded: curl https://raw.githubusercontent.com/wiki/charlierobson/textgame/@-Text.md >y.md
* ['\x93', '\x98', '\x99', '\x9c', '\x9d'] is the set of utf-8 chars used. 
  * en-dash, left single quote, right single quote, left double quote, right double quote
* remove utf-8 streams using:
  * cat y.md | iconv -t ASCII//TRANSLIT > y2.md
* Run de-utf'd through a parser to extract the section offsets and related metadata.
* exmeta.py takes the raw md and generates a file per chapter block
* Compile images, music, text sections into WAD
* Just write a player
