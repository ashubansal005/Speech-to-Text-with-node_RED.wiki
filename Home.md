Welcome to the Speech-to-Text-with-node_RED wiki!
Overview
The Watson Speech to Text service can be used anywhere voice-interactivity is needed. The service is great for mobile experiences, transcribing media files, call centre transcriptions, voice control of embedded systems, or converting sound to text to then make data searchable. Supported languages include:

Brazilian Portuguese
Korean
French
US English
Mandarin
Japanese
UK English
Spanish
Arabic

steps of this project is
step 1: open our IBM id and then goto catalog.
step 2: search for Speech to Text and click Enter.
step 3: create it . and select region Dallas if london is not working.
step 4: create new credential and go on show credential and copy the API into notepad.
step 5: return to catalog , search node-RED
step 6: select region london and create .
step 7: open node-RED
step 8: goto managepalette>>install , type microphone and install 2nd option "node-red-contrib-browser-utils"
step 9: Drop 
        a. file inject
        b. speech to text
        c. debug
step 10: Download an speech in audio in wav format
step 11: paste the API in speech to text mode and select language anyone and quality narrow band model, click done
step 12: double click on debug and type output as Transcription, click done
step 13: open the downloaded audio file in file inject 
step 14: connect all 3
step 15: again open audio file
step 16: deploy this arrangement
step 17: click on debug message 
step 18: result is here