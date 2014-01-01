#### Better logic

Remove exception handling and the JS argument from the API/call method.

Try and remove the concept of "valid classes" from the API class.

Create two new classes, "App" for the web app, and "PublicAPI" for the public API interface.

The App class should be able to access all methods, the PublicAPI class will contain the "valid class" logic.

Exception handlers will be in the respective classes.

The "pages" will create App or PublicAPI objects.