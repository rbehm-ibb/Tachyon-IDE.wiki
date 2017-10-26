There are two functions to display help information:

**1. Info->ShowDocs**

Lets you open any pdf in the doc folder in the application dir.

**2. HELP side bar**

There are some help text for Tachyon words created by Peter. Put these into the folder help in the application dir.
On program start these are parsed and the extracted information is displayed in the help sidebar.
The simple parser expects the help/*TXT files to have the following format:
    --- Pin outputs - all set DIRA automatically
    LOW ( pin -- )			Make the pin a LOW output (Sets DIRA)
    HIGH ( pin -- )			Make the pin a HIGH output (Sets DIRA)
    FLOAT ( pin -- )		Make the pin an input (Resets DIRA)

* Lines starting with --- will be added to the description of all following words.

* Word descriptions are one line, containing a (

* The first word (delimited by <space>) will be taken as the FORTH word.
* anything between the following ( ) will be taken as the parameters ( stack-in -- stack--out) 
* the rest of the line will be taken as the description.

Below the sidebar will be the list of found words is a text display. Clicking one row in the help will fill this text field with a better formatted description.

### Idea for extension
Couple this help function with the editor. If the cursor is on a word, automatically display its description.

