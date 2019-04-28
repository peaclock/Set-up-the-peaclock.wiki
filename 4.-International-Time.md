Running "saveDict.py" creates a .txt database of cities and timezones.
If you look inside saveDict.py, you will see a link referenced. This link contains a zipfile of 15000 cities with their timezone data. This function allows you to run it once on your Pi, and it creates a textfile with two columns: city and timezone.

Inside the main code, you will see that it opens this file and creates a dictionary. The key is the city (first column of textfile) and the value is the timezone (second column of textfile).

To use the International Time feature:
* Alexa call
* Alexa sends city name to Raspberry Pi
* Code searches for city in created dictionary from .txt database 
* Finds corresponding timezone
* Python code calculates needed servo run time (see "Servo Control" page)

