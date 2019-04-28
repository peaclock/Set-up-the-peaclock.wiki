**Alexa Call:**

First, be sure that both hands are set to 12:00.

Start the Peaclock:

* "Alexa, tell my Peaclock turn on"


Set the Peaclock to an international time:

* “Alexa, ask my Peaclock time in Atlanta”
* “Alexa, ask my Peaclock time in Los Angeles”
* “Alexa, ask my Peaclock time in Beijing”

***

**How it works:**

* Pi is connected to the server that is running the code
* Alexa receives an invocation
* Alexa sends statement to the Raspberry Pi server
* Server is referenced as an 'Endpoint' in the Alexa interaction model
* Statement is deciphered by Raspberry Pi Python code using Flask-Ask
* Receives invocation and determines which portion of code to run


