# Walkthrough 5-3: Handle specific types of errors


In this walkthrough, you continue to work with the application’s default error handler. You will:

- Review the possible types of errors thrown by different processors.
- Create error handler scopes to handle different error types.

![screenshot](images/p200-042.png)


![screenshot](images/p200-043.png)


## Starting file


If you did not complete the previous walkthrough, you can get a starting file in the solutions folder of the student files ZIP located in the Course Resources.


## Review the possible types of errors thrown by a Web Service Consumer operation


1. Return to **implementation.xml**.
2. Navigate to the properties view for the Get flights Consume operation in getDeltaFlights.
3. Select the **Error Mapping** tab.
4. Click the **Add new mapping** button and review (but don’t select!) the **WSC** error types.

![screenshot](images/p201-044.png)


## Review the possible types of errors thrown by a REST Connector operator


5. Navigate to the properties view for the **Get flights** operation in **getAmericanFlights**.
6. Select the **Error Mapping** tab.
7. Click the **Add new mapping** button, and review (but don’t select!) the **AMERICAN-FLIGHTS-API** error types.

![screenshot](images/p201-045.png)


## Review the possible types of errors thrown by a Validator operation


8. Navigate to the properties view for the **Is true** validator in **getFlights**.
9. Select the **Error Mapping** tab.
10. Click the **Add new mapping** button and locate (but don’t select!) the **VALIDATION** error type.

![screenshot](images/p202-046.png)


## Add a second error handler scope to catch Web Service Consumer connectivity errors


11. Return to **global.xml**.
12. Add a second **On Error Propagate** to **globalError_Handler**.
13. If necessary, drag and drop it so it is the first scope inside the error handler.

![screenshot](images/p202-047.png)


14. Return to the course **snippets.txt** file and copy the expression for the error type.
15. Return to **global.xml** in Anypoint Studio.
16. In the properties view for the new **On Error Propagate**, set the error type by pasting the expression you copied.

```
WSC:CONNECTIVITY, WSC:INVALID_WSDL
```


![screenshot](images/p203-048.png)


17. Add a Transform Message component to the new **On Error Propagate** and set its display name to **Data unavailable**.

![screenshot](images/p203-049.png)


18. In the Transform Message properties view, change the output type to **application/json**.
19. Add a message property to the output JSON and give it a value of **Data unavailable.** **Try later**.
20. For development purposes, concatenate the **error.description** to the message; be sure to use the auto-completion menu.
21. Coerce the variable to a String.

![screenshot](images/p204-050.png)


## Test the application


22. Save the file to redeploy the project.
23. In Advanced REST Client, make another request to http://localhost:8081/flights?airline=delta&code=PDX; you should now get a 500 Server Error response with your new Data unavailable message.

![screenshot](images/p204-051.png)


24. Change the code to make a request to http://localhost:8081/flights?airline=delta&code=FOO; you should still get a 500 Server Error response with the Invalid destination JSON message. This should also not be a server error, but either a 4XX bad request or a 200 OK with an appropriate message. You will handle this error differently in the next walkthrough.

![screenshot](images/p204-052.png)


![screenshot](images/p204-053.png)


25. Return to Anypoint Studio.
26. Stop the project.
