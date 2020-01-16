# ISTT Result

> The computer itself is kind of another human being. You just need to give it instructions.

This project uses "Megamind's" Android app api to get the result. The api looks like this: _http://nuresult.megaminds.co/api/results/_

We pass the registration number to the api endpoint and perform a get request. The request generally returns an error as the api requires users to pass a valid cookie to authenticate. And it also requires a custom user-agent _"okhttp/3.12.0"_. After getting the result as json response we cut-down our desired values and again generate a json and return as our middleware requires a json response.

This Flask app works an api caller and also an api service in a nutshell. The project is hosted under heroku as a free service.

__The result it returns look like this:__
```json
{"messages":[{"text":"MD. MAZEDUR RAHMAN\nREG:16502001304\nCollege: INSTITUTE OF SCIENCE TRADE & TECHNOLOGY, PANTHAPATH, DHAKA.\n\nSemester: 1\nCGPA: 2.136\nSubject: Introduction to Computer System\nResult: B-\nSubject: Programming Language\nResult: C+\nSubject: Programming Language practical\nResult: NA\nSubject: Physics(Electricity and Magnetism)\nResult: D\nSubject: Differential Calculus and Co-ordinate Geometry\nResult: C+\nSubject: English\nResult: D\n\nSemester: 2\nCGPA: 2.5\nSubject: Data Structure\nResult: A\nSubject: Data Structure Practical\nResult: A\nSubject: Introduction to Electrical Engineering\nResult: C\nSubject: Introduction to Electrical Engineering Practical\nResult: A\nSubject: Integral Calculus and Differential Equation\nResult: C+\nSubject: Statistics and Probability\nResult: F\nSubject: Discrete Mathematics\nResult: B-\n\nSemester: 3\nCGPA: 1.55\nSubject: Object Oriented Programming\nResult: F\nSubject: Object Oriented Programming Practical\nResult: B+\nSubject: Operating System\nResult: D\nSubject: Digital Logic Design\nResult: C+\nSubject: Digital Logic Design Practical\nResult: B+\nSubject: Mathematics for CSE\nResult: F\nSubject: Electronic Devices and Circuits\nResult: F\nSubject: Electronic Devices and Circuits Practical\nResult: B+\nSubject: Basic Accounting\nResult: C\n"}]}
```

As the main api is extracted from megamind's android app using reverse engineering it is unauthorized and is being instructed to use it on your own risk. __The author(s) is not responsible for any kind of problem you face.__

_Take care!_