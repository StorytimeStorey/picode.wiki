
## Most Important:
- We should focus on the following in this order:
    - Relays
        - Safety Measures
    - Testing
    - Graphing

## Relay testing
- Check if relay test_mode is on
- Go through active pins and turn them on/off for 5 seconds each
- print during each test
- turn test_mode false and run normally

## Updates/git attributes
- git.ignore data and put it back in the code directory
- figure out how updating works and implement it

## Alerts:
- if an element is on too long, send alarm
- might be good at have emergency on/off operable from bot
- bot will be able to access alert history csv
- triggered alert will create graph of temp/hum of the day
    - graph to show temp, hum, and on/off states of systems for that day


## Bot:
- implement graph responses, allowing for more time options on request. 
    - may tie into advanced alerts requests

### Graph:
- request "graph X"    
    - X days, weeks, months, years desired               
- temp/hum


## Bot Set-up
- visit discord.com/developers
- click on applications
- click new application
- go to the bot tab and click 'add bot'
- from this page you can copy the token that will be used to write the code for your bot
- scroll down and enable all 'priveleged gateway intents'
- go to OAuth2 --> URL Generator
- under scopes, select bot
- under bot permissions, select 'Read Messages/View Channels', 'Send Messages' and 'Attach Files'
- copy and paste the link into your browser, this will prompt you with questions regarding permissions you want the bot to have in the server. Select the same permissions as the previous step. The bot should now be added to the server.
- In discord, go to settings --> advanced and activate Developer Mode



# TO BE CONSIDERED:
- code for tiggering camera
   - have save to specific directory
   - Be able to tell bot when certain run is finished
   - have it generate a gif automatically
   - have it remove the photos and save it to a different directory
- more advanced graphing