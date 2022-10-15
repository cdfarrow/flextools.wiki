Introduction
============
FLExTools version 2 is the current version. It supports:
* FieldWorks 9 (32 bit and 64 bit) **Note:** _FLExTools currently doesn't work with FieldWorks 9.1.15+_
* Python 2.7, 3.5-3.8 (As of December 2021 the pythonnet library doesn't support > 3.8)
* Windows (32 bit and 64 bit)

Linux (Ubuntu) support is nearly complete.

Setup
=====

Windows
-------
1. Install [Python 2.7 or 3.8](https://www.python.org/downloads/windows/), choosing 32 or 64 bit to match the FieldWorks installation.

2. Get FLExTools with either:
  * ```git clone https://github.com/cdfarrow/flextools.git```; OR
  * Download and install the [zip file](https://github.com/cdfarrow/flextools/archive/master.zip)

3. Install FLExTools with:
```
   pip install -r requirements.txt
   (OR py -m pip install -r requirements.txt)
```

4. Run FLExTools using the script file ``FlexTools.vbs``. Note: If you have a version of Python later than 3.8 installed, then you may need to edit the FlexTools.bat to override the Python version with ``py -3.8``.)

For debugging, run ``FlexTools_Debug.bat`` and check ``flextools.log`` for more information.

Linux
-----
(Information coming soon...)

Modules
=======
The following modules are included in FLExTools:
* Reports
  * Incomplete_Analyses: reports all the words in the text corpus that haven't been fully analysed.
  * Lexeme_Usage_In_Corpus: counts usage of lexemes in the text corpus.
  * Text_Statistics: reports word-counts and averages for all texts.
  * Lexicon_Statistics: reports how many senses have definitions and examples.
  * Project_Information: lists the project's writing systems, custom fields, and parts of speech.

* Export
  * Dump_All_Headwords_To_File: writes all headwords to a text file.
  * Dump_Published_Headwords_To_File: writes all published headwords to a text file.
  * Dump_Semantic_Domains_To_File: writes the whole semantic domain list to a text file.
  * Dump_Texts_To_File: writes all texts to a text file.

* Duplicates
  * Find_Duplicate_Definitions: finds duplicate definitions in the same entry.
  * Find_Duplicate_Entries: finds potential duplicate entries and tags them ready for merging.
  * Merge_Entries: merges entries according to user-defined control tags.
  * Merge_Senses: merges duplicate senses.

* Chinese
  * Update_Tonenumber_Fields: generates Pinyin with tone numbers from Chinese characters.
  * Update_Pinyin_Fields: generates Pinyin with tone diacritics from the tone numbers.
  * Update_Reversal_Index_Sort_Field: generates a Chinese sort field for the Chinese Reversal Index.
  * Generate_Reversal_Index_Sort_Field_Only: generates the sort field for the Chinese Reversal Index without updating Pinyin in the lexicon.

* Utilities
  * Approve_Spelling_of_Numbers: sets the spelling status to Approved for all numerical wordforms (e.g. "100".)

Migrating from FLExTools 1
==========================
Modules written for FLExTools 1 need several minor changes to work with FLExTools 2. 

See the [Migration Guide](./FLExTools-1to2-Migration-Guide)

Further Information
===================
* FLExTools runs as a .NET application (using [Python.NET](https://github.com/pythonnet/pythonnet)), which means that any .NET libraries can be used by FLExTools modules.
* FLExTools uses the [flexlibs](https://github.com/cdfarrow/flexlibs) library to interface with Fieldworks.
